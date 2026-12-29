#-------------------------------------- Genetic Algorithm for Multiple Sequence Alignment (MSA) -------------------------------

## Overview

This project implements a Genetic Algorithm (GA) for optimising Multiple Sequence Alignment (MSA) of DNA and protein sequences, inspired by the SAGA (Sequence Alignment by Genetic Algorithm) approach.

The algorithm uses evolutionary computation techniques to explore potential alignments and improve their quality through selection, crossover and mutation, using a Sum-of-Pairs (SP) scoring function.

## Key Features

- Multiple sequence alignment of biological sequences.
- FASTA file processing using Biopython.
- BLOSUM62 and custom substitution matrices.
- Sum-of-Pairs fitness evaluation.
- One-point crossover.
- Four gap-based mutation operators.
- Elitism and stochastic remainder selection.
- Configurable algorithm parameters.
- Reproducible experiments using random seeds.
- Convergence analysis and performance evaluation.
- Export of optimised alignments in FASTA format.

## Algorithm Workflow

1. **Population Initialisation:** Generate an initial population of random, valid multiple sequence alignments.
2. **Fitness Evaluation:** Evaluate alignment quality using Sum-of-Pairs scoring.
3. **Selection:** Select individuals through elitism and stochastic remainder selection.
4. **Crossover:** Combine genetic information from two parent alignments.
5. **Mutation:** Modify gap positions to explore new potential alignments.
6. **Population Evolution:** Generate new populations while preserving the best solutions.
7. **Termination:** Stop when the maximum number of generations or the patience threshold is reached.
8. **Output:** Export the best alignment found.

## Mutation Operators

| Operator | Description |
|---|---|
| INSERT | Inserts a random block of gaps. |
| DELETE | Removes a randomly selected gap block. |
| MOVE | Moves a gap block one position to the left or right. |
| MULTI_DELETE | Removes overlapping gap blocks from multiple sequences. |

## Technologies and Skills

- Python
- Biopython
- Matplotlib
- Computational Biology
- Bioinformatics
- Genetic Algorithms
- Evolutionary Computation
- Sequence Alignment
- Algorithm Optimisation
- Data Structures
- Experimental Analysis

## Installation

The project was developed using Python 3.13.2.

Install the required libraries:

```bash
pip install biopython matplotlib
```

## Usage

Place the FASTA sequence file and substitution matrix in the `INPUT` directory.

Run the genetic algorithm:

```bash
python main.py
```

The program provides an interactive interface to configure the algorithm parameters.

The best alignment is saved in:

```text
OUTPUT/best_msa.fasta
```

## Default Parameters

| Parameter | Default Value |
|---|---|
| Substitution matrix | BLOSUM62 |
| Random seed | 42 |
| Gap penalty | -8 |
| Population size | 100 |
| Maximum initial offset | 10 |
| Elite fraction | 0.5 |
| Crossover probability | 0.5 |
| Maximum generations | 500 |
| Patience | 50 |

## Experimental Evaluation

The genetic algorithm was evaluated using a dataset containing 13 cytochrome c protein sequences from different organisms.

Four experiments were conducted to assess algorithm performance:

- Performance across ten independent random seeds.
- Comparison against random search.
- Individual contribution of crossover and mutation operators.
- Population evolution and convergence analysis.

### Experimental Results

| Method | Mean Best SP Score | Standard Deviation |
|---|---:|---:|
| Genetic Algorithm | **31,630.4** | 937.3 |
| Mutation Only | 31,334.0 | 0.0 |
| Random Search | 1,423.5 | 1,643.9 |
| Crossover Only | -2,610.6 | 1,012.5 |

The genetic algorithm outperformed random search across all ten random seeds. Mutation was identified as the main contributor to alignment improvement, while the combination of crossover and mutation achieved the highest average score.

These results are specific to the dataset, scoring function and experimental parameters. The random-search comparison uses a nominal evaluation budget that does not count both candidate offspring evaluated during crossover. Global optimality is not guaranteed.

To reproduce the experiments:

```bash
python test.py
```

## Project Structure

| File | Description |
|---|---|
| `main.py` | Main genetic algorithm implementation |
| `utils.py` | Sequence processing and supporting functions |
| `Population_initialization_1.py` | Initial population generation |
| `Scoring_2.py` | Sum-of-Pairs scoring |
| `Crossover_3.py` | Crossover implementation |
| `Mutations_4.py` | Mutation operators |
| `Selection_5.py` | Selection strategies |
| `Termination_6.py` | Stopping criteria |
| `test.py` | Experimental evaluation |
| `INPUT/` | Biological sequences and substitution matrices |
| `OUTPUT/` | Generated alignments and experimental plots |
| `REPORT.pdf` | Detailed methodology and experimental results |

## Future Improvements

- Implement additional mutation and crossover operators.
- Explore adaptive mutation probabilities.
- Integrate alternative scoring functions and gap penalty models.
- Evaluate performance on larger and more diverse biological datasets.
- Benchmark against established multiple sequence alignment tools.

## Authors

This project was collaboratively developed by:

- **Beatriz Fernandes** — [GitHub](https://github.com/Bettyfernandes)
- **Raquel Hernanz** — [GitHub](https://github.com/RaquelHernanz)

## Reference

Notredame, C., & Higgins, D. G. (1996). SAGA: Sequence Alignment by Genetic Algorithm.

This project is an independent implementation inspired by the SAGA approach.
