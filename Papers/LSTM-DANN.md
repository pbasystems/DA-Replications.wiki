# Remaining Useful Lifetime Prediction via Deep Domain Adaptation

This paper is the first paper  I found related to Predictive Maintenance where uses the domain adaptation to align the source and target domains.

# Model Architecture

Overall model architecture as follows:

```mermaid
flowchart TD
    Input["Input Tensor x<br/>(batch_size, sequence_length, input_size)"]
    subgraph FE["1. Feature Extractor"]
        FExt["FeatureExtractor<br/>(LSTM + Projection)"]
    end
    Features["Latent Feature Representation<br/>(batch_size, f_size)"]
    subgraph RegBranch["2. Task Regressor Branch"]
        Reg["Regressor<br/>(MLP Head)"]
        RegOut["Regression Output<br/>(batch_size, 1)"]
    end
    subgraph ClfBranch["3. Domain Adversarial Branch"]
        GRL["Gradient Reversal Layer (GRL)<br/>Forward: identity<br/>Backward: -alpha * ∇"]
        RevFeat["Reversed Features<br/>(batch_size, f_size)"]
        Clf["Classifier<br/>(Domain MLP Head)"]
        ClfOut["Domain Classification Output<br/>(batch_size, 1)"]
    end
    Input --> FExt
    FExt --> Features
    
    Features --> Reg
    Reg --> RegOut
    
    Features --> GRL
    GRL --> RevFeat
    RevFeat --> Clf
    Clf --> ClfOut

```

## Feature Encoder

The feature encoder is a LSTM based model that extracts the latent feature representation from the input sequence. For different tasks, the feature encoder size is different as given in the paper.

```mermaid
flowchart TD
    In["Input Tensor x<br/>(batch_size, sequence_length, input_size)"]
    
    subgraph LSTM_Block["Recurrent Processing"]
        LSTM["nn.LSTM(<br/>input_size, lstm_hidden_size,<br/>num_layers, batch_first=True<br/>)"]
        Extract["Extract Last Layer Hidden State: hn[-1]<br/>(batch_size, lstm_hidden_size)"]
    end
    
    subgraph Dense_Block["Feature Projection Head"]
        Act["nn.ReLU()"]
        Drop["nn.Dropout(p=dropout)"]
        Linear["nn.Linear(lstm_hidden_size, f_size)"]
    end
    
    Out["Feature Representation<br/>(batch_size, f_size)"]
    In --> LSTM
    LSTM --> Extract
    Extract --> Act
    Act --> Drop
    Drop --> Linear
    Linear --> Out
```

## Classifier
The classifier is a MLP based model that takes the feature representation as input and outputs weather the input sequence belongs to the source or target domain. As given in the paper, the classifier architecture is also depend on the task.

```mermaid
flowchart TD
    In["Reversed Features<br/>(batch_size, feature_size)"]
    
    subgraph Layer1["Hidden Layer 1"]
        L1["nn.Linear(feature_size, classifier_first_hidden_size)"]
        R1["nn.ReLU()"]
        D1["nn.Dropout(p=dropout)"]
    end
    Cond{"classifier_second_hidden_size == 0?"}
    subgraph DirectOutput["1-Hidden-Layer Path (Default)"]
        OutLinear1["nn.Linear(classifier_first_hidden_size, 1)"]
    end
    subgraph Layer2["2-Hidden-Layer Path"]
        L2["nn.Linear(classifier_first_hidden_size, classifier_second_hidden_size)"]
        R2["nn.ReLU()"]
        D2["nn.Dropout(p=dropout)"]
        OutLinear2["nn.Linear(classifier_second_hidden_size, 1)"]
    end
    Out["Domain Classification Output (Logit)<br/>(batch_size, 1)"]
    In --> L1 --> R1 --> D1 --> Cond
    Cond -- "Yes (== 0)" --> OutLinear1 --> Out
    Cond -- "No (> 0)" --> L2 --> R2 --> D2 --> OutLinear2 --> Out
```

## Regressor

The regressor is a MLP based model that takes the feature representation as input and outputs the RUL value. The regressor architecture is also depend on the task.

```mermaid
flowchart TD
    In["Extracted Features<br/>(batch_size, feature_size)"]
    
    subgraph Layer1["Hidden Layer 1"]
        L1["nn.Linear(feature_size, regressor_first_hidden_size)"]
        R1["nn.ReLU()"]
        D1["nn.Dropout(p=dropout)"]
    end
    Cond{"regressor_second_hidden_size == 0?"}
    subgraph DirectOutput["1-Hidden-Layer Path (Default)"]
        OutLinear1["nn.Linear(regressor_first_hidden_size, 1)"]
    end
    subgraph Layer2["2-Hidden-Layer Path"]
        L2["nn.Linear(regressor_first_hidden_size, regressor_second_hidden_size)"]
        R2["nn.ReLU()"]
        D2["nn.Dropout(p=dropout)"]
        OutLinear2["nn.Linear(regressor_second_hidden_size, 1)"]
    end
    Out["Regression Output<br/>(batch_size, 1)"]
    In --> L1 --> R1 --> D1 --> Cond
    Cond -- "Yes (== 0)" --> OutLinear1 --> Out
    Cond -- "No (> 0)" --> L2 --> R2 --> D2 --> OutLinear2 --> Out

```


## GRL (Gradient Reversal Layer)

This layer reverses the gradient during backpropagation, allowing the model to learn a domain-invariant representation. This layer doesn't change the forward pass.

# Setup

- If you want to log the metrics to wandb, please setup .env with `WANDB_API_KEY=your_wandb_api_key`
- Otherwise, please set the `use_wandb` flag to `False` in the line 145 in the [run_experiment](https://github.com/pbasystems/DA-Replications/blob/main/run_experiment.py)

# Running the Model

- To run the model,
  ```bash
  uv run run_experiment.py
  ```
- Default task will be `FD001` to `FD0002`.
- If you want to change the task,
  1. You can change the`lstm_dann` in the config/config.yaml to your desired task (There should be a specific file in the config/lstm_dann for each task with the task name as the filename).
  2. Alternatively, you can specify the task name directly when running the model:
  ```bash
  uv run run_experiment.py lstm_dann=<task_name>
  ```
  where `<task_name>` is the name of the task you want to run.
