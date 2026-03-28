# Contributing to momo-mukashi

Welcome! This is an open-source research project. We'd love your contributions.

## Ways to Contribute

### 1. Implementation Examples
Add code examples showing how to use hashing for memory recall:
- FAISS LSH examples
- Custom Python implementations
- Integration with specific frameworks
- Real-world use cases

### 2. Benchmarks & Performance Data
Share performance metrics from your systems:
- Hardware: CPU, memory, GPU (if applicable)
- Dataset: Size, dimensionality, embeddings type
- Results: Latency (P50/P95/P99), accuracy (recall@5), memory usage
- Parameters: Number of hash functions, bucket size, etc.

### 3. Research & Analysis
- Add new methods to compare (e.g., sketching techniques)
- Analysis of trade-offs
- Cost analysis for production systems
- Case studies from real deployments

### 4. Documentation
- Clarifications or improvements to existing docs
- More code examples
- Tutorial for getting started
- Troubleshooting guides

### 5. Bug Reports & Issues
- Found an error in the analysis?
- Know of a relevant paper we missed?
- Have an optimization suggestion?
- Open an issue!

## Guidelines

### For Code Contributions
- Include your hardware specs and dataset info
- Benchmark before/after if performance-related
- Add comments explaining what the code does
- Include a simple example in the code

### For Benchmark Data
Please provide:
```
Hardware: [CPU model, RAM, GPU if used]
Dataset: [Size N, dimensionality D, embedding model used]
Method: [LSH/HNSW/etc with specific parameters]
Results:
  - Latency P50: XXms
  - Latency P95: XXms
  - Latency P99: XXms
  - Recall@5: XX%
  - Memory: XXMb
System: [Linux/macOS/Windows, Python version]
```

### For Research
- Link to papers if referencing academic work
- Explain key findings in your own words
- Include benchmarks if possible
- Cite sources

## Getting Started

1. **Fork** the repository
2. **Clone** your fork: `git clone https://github.com/YOUR-USERNAME/momo-mukashi.git`
3. **Create a branch**: `git checkout -b add-faiss-example`
4. **Make your changes**
5. **Commit with clear messages**: `git commit -m "Add FAISS vector search example"`
6. **Push**: `git push origin add-faiss-example`
7. **Open a Pull Request** with description of what you added

## Code Style

- Use clear, descriptive variable names
- Comment non-obvious code sections
- Keep examples simple and runnable
- Test your code before submitting

## Documentation Style

- Use clear headings (# ## ###)
- Include code examples where relevant
- Link to related resources
- Keep paragraphs short and scannable

## Questions?

- **How do I get started with LSH?** → See HASHING_QUICK_REFERENCE.md
- **Need more details?** → See HASHING_FOR_MEMORY_RECALL.md
- **Looking for implementation examples?** → Check the GitHub links in README.md
- **Something unclear?** → Open an issue, we'll help!

## Recognition

Contributors will be:
- Listed in this CONTRIBUTING.md (with permission)
- Mentioned in commit history
- Credited in documentation improvements

## Code of Conduct

- Be respectful and inclusive
- Focus on ideas, not personalities
- Assume good intentions
- Help others learn

---

**Thank you for contributing to faster memory for AI!** 🍑

Questions? Open an issue or email robert@reillydesignstudio.com
