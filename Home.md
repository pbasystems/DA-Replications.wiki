# Welcome to the DA-Replications wiki!

Goal of this repository is to replicate the already available methods for the domain adaptaion for Predictive Maintenance.

## Structure of the Repository

The structure of the repository may be changed time to time. But main structure would be the same.
Main structure as follows:

- configs
- Data
- docs
- src
  - common
  - [papers]
  - [utils]
- tests

I haven't fully configured the config system yet. So currently you can see the files needed for the specific papers.

> [!NOTE]
> Usually branches of the repository will be like,
> - Implementation - `implementation/paper/[paper_name]`
> - Fix - `fix/paper/[paper_name]`
> - Refactor - `refactor/paper/[paper_name]`


# Setup

To set up the environment, 
- First clone the repository 
```bash
git clone https://github.com/pbasystems/DA-Replications
```
- Then install the dependencies (we recommend to use [uv](https://docs.astral.sh/uv/))
```bash
uv sync
```
