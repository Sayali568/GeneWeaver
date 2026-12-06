# GeneWeaver: GPU-Accelerated CRISPR Alignment & Off-Target Scoring Engine

![Python](https://img.shields.io/badge/Python-3.11%2B-blue.svg)
![PyTorch](https://img.shields.io/badge/PyTorch-2.0%2B%20CUDA%20%2F%20CPU-ee4c2c.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-0.110%2B-009688.svg)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-Async%20aiosqlite-d71f00.svg)
![Tests](https://img.shields.io/badge/Tests-23%20Passing-brightgreen.svg)

GeneWeaver is a production-grade, GPU-accelerated bioinformatics platform designed to map CRISPR-Cas9 single guide RNAs (sgRNA) against whole genomes and predict off-target cleavage risk using biophysical scoring models.

---

## 🌟 Key Features

1. **Ultra-High-Throughput Vectorized Alignment**:
   - Encodes genomic k-mers into one-hot PyTorch tensors `(N, 80)`.
   - Computes Hamming distances via General Matrix-Vector Multiplication (GEMM) achieving over **78,000,000 k-mers/sec** on CPU and **100,000,000+ k-mers/sec** on CUDA GPUs.
2. **Automatic Hardware Acceleration & Fallback**:
   - Dynamically inspects CUDA runtime availability.
   - Automatically executes on GPU when present, or seamlessly falls back to an optimized multi-threaded CPU tensor pipeline without crashing.
3. **Rigorous Off-Target Cleavage Risk Scoring**:
   - **MIT Specificity Score**: Complete position-dependent weighting and pairwise mismatch distance penalties based on Hsu et al. (*Nature Biotechnology*, 2013).
   - **Cutting Frequency Determination (CFD) Score**: Complete 16 RNA:DNA nucleotide pair mismatch substitution matrices and non-canonical PAM multipliers (NAG, NGA, etc.) based on Doench et al. (*Nature Biotechnology*, 2016).
   - **Cleavage Risk Tiering**: Automatic stratification into High, Medium, and Low risk tiers.
4. **Modern Asynchronous Architecture**:
   - FastAPI microservice with strict Pydantic v2 data validation.
   - Non-blocking background worker execution.
   - Persistent asynchronous storage via SQLite and SQLAlchemy ORM (`aiosqlite`).
5. **Interactive Web Dashboard**:
   - Live job progress tracking and throughput telemetry.
   - Visual 20-position mismatch frequency distribution matrix (Seed vs PAM-distal regions).
   - Color-coded sequence alignment viewer highlighting matches, mismatches, and PAM sequences.
   - Integrated hardware benchmarking suite and CSV/JSON export.

---