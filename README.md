# Columnar Storage Benchmark
A Python-based benchmark comparing CSV and Apache Parquet in terms of storage efficiency, filtered data retrieval, and column projection performance.

## Project overview
This project investigates the advantages of columnar storage using a synthetic dataset containing 5 million records. Originally developed as a university assignment, the project was improved to include reproducible data generation, repeated performance measurements, data validation, and visualizations.

## Technologies used
- Python
- NumPy
- Pandas
- Apache PyArrow
- Matplotlib
- Jupyter Notebook
- Google Colab

## Features
- Synthetic dataset generation with a fixed random seed
- CSV and Parquet file storage
- Snappy compression
- Storage size comparison
- Filtered data retrieval
- Column projection
- Data validation
- Repeated performance measurements
- Performance visualization

## Dataset
The dataset contains 5,000,000 records and four columns:

|Column    | Description  |
|--- |---|
|id        | Unique record identifier |
|timestamp | Record timestamp |
|category  | Category from A to E |
|value_1   | Random numerical value |

## Benchmark results 
| Metric | CSV | Parquet |
|--- |---: |---:|
|Storage size | 229.68 MiB | 92.71 MiB |
|Filtered retrieval | 7.8561 s | 0.4598 s |
|Column projection | 1.9961 s | 0.3683 s |

## Key findings
- Storage reduction: 59.64%
- Filtered retrieval speedup: 17.09x
- Column projection speedup: 5.42x
Execution times represent the median of three measurements performed in Google Colab.

## Project structure
```
Columnar-Storage-Benchmark
|-- benchmark.ipynb
|--README.md
|--requirements.txt
|--.gitignore
```

## Installation
Install the required Python libraries:
```bash
pip install -r requirements.txt
```

## Usage
Open benchmark.ipynb in Jupyter Notebook, VS Code, or Google Colab and execute all cells in order. The CSV and Parquet datasets are generated automatically.

## Limitations
Benchmark results may vary depending on hardware, software versions, system caching, and dataset characteristics.

## Future improvements
- Comparison of additional compression algorithms
- Memory usage benchmarking
- Experiments with larger datasets
- Comparison with additional storage formats

## Author
Chasan Emin
Digital Systems Student - University of Piraeus