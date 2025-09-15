# Assignment: Single Machine Parallelization

This assignment involves processing email data from the Enron corpus to explore single-machine parallelization techniques using Python's multiprocessing capabilities. Students will compare serial versus parallel processing performance while analyzing a large dataset of corporate emails.

## Learning Objectives

By completing this assignment, you will:
- Implement file system traversal and data collection techniques
- Build email parsing functions using Python's email library
- Apply map-reduce paradigms for data processing
- Compare serial vs parallel processing performance using multiprocessing
- Analyze large datasets using pandas for statistical insights

## Prerequisites

**Python Environment:**
- Python 3.8 or higher
- uv package manager for dependency management

**Install uv:**
- macOS/Linux: `curl -LsSf https://astral.sh/uv/install.sh | sh`
- Windows: `powershell -c "irm https://astral.sh/uv/install.ps1 | iex"`

**Setup Project:**
```bash
# Sync dependencies (if pyproject.toml exists)
uv sync

# Or install packages as needed
uv pip install <package-name>
```

**Recommended Instance:**
- AWS EC2 instance (t3.large recommended)
- VSCode with Remote-SSH extension
- Sufficient storage for 79,429+ email files

## Environment Setup

1. **AWS EC2 Instance:**
   - Launch EC2 instance (t3.large recommended)
   - Configure security group for SSH access
   - Connect using VSCode Remote-SSH extension

2. **Development Environment:**
   - Install VSCode extensions: Remote-SSH, Jupyter, Python
   - Clone your assignment repository to the EC2 instance
   - Set up Python environment using uv

3. **Python Environment Setup:**
   ```bash
   # Install uv if not already installed
   curl -LsSf https://astral.sh/uv/install.sh | sh
   
   # Clone and setup repository
   git clone <your-repo-url>
   cd <your-repo-name>
   
   # Install dependencies and activate environment
   uv sync
   source .venv/bin/activate
   ```

4. **Jupyter Setup:**
   ```bash
   # Install Jupyter kernel for the virtual environment
   uv pip install ipykernel
   python -m ipykernel install --user --name=parallel-python
   ```

   **Important**: When opening the notebook files in Jupyter or VSCode, make sure to select the `parallel-python` kernel that you just created. This ensures you're using the correct virtual environment with all required dependencies.

5. **Configure AWS Access:**
   - Set up your personal S3 bucket: `{NET_ID}-dsan6k-fall2024`
   - Configure AWS CLI with proper credentials
   - Ensure proper IAM permissions for S3 access

6. **Download Dataset:**
   - Copy from class bucket: `s3://bigdatateaching/enron/maildir.zip`
   - Download to `/tmp` directory on your EC2 instance

## Grading Rubric

| Component | Points | Description |
|-----------|--------|-------------|
| Task 1: File Path Collection | 10 | Collect all email file paths using pathlib |
| Task 2: Email Processing Function | 10 | Build `email_process()` function |
| Task 3: Serial vs Parallel Processing | 30 | Implement and compare processing methods |
| Task 4: Map-Reduce Analytics | 30 | Find frequent emailers using map-reduce |
| Task 5: Pandas Analysis | 20 | Top senders/receivers analysis |
| **Total** | **100** | |

## Assignment Components

### Required Deliverables

**Main Notebook:** `parallelization-assignment.ipynb`
- Open and run using VSCode Jupyter extension on EC2
- Complete all coding tasks within the notebook
- Implement functions as specified
- Generate required output variables

**Python Script:** `process_emails.py`
- Extract multiprocessing code from notebook
- Compare serial vs parallel processing performance
- Accept command line arguments for maildir path

**Output File:** `soln.json`
- Auto-generated results file
- Contains performance metrics and analytics results
- Required for grading validation

### Key Functions to Implement

1. **File Collection:** Use `pathlib.Path` to collect email file paths
2. **Email Parser:** `email_process(email_file_path: str) -> Dict`
3. **Analytics Function:** `get_to_from_counts(email_dict) -> List[Tuple]`
4. **Multiprocessing Script:** Performance comparison implementation

## Submission Instructions

### Development Environment
- Work entirely within EC2 instance via VSCode Remote-SSH
- Use Jupyter notebooks through VSCode Jupyter extension
- Use `/tmp` directory for large dataset storage
- Maintain code organization and documentation

### Required Files for Submission
1. `README.md` (this file)
2. `parallelization-assignment.ipynb` (completed notebook)
3. `soln.json` (generated results file)

### Submission Process
```bash
# Stage files for commit
git add README.md parallelization-assignment.ipynb soln.json

# Create final submission
git commit -m "final-submission"
git push origin main
```

**Important:** Do not modify your repository after the "final-submission" commit.

## Output File Format

The `soln.json` file must contain these exact key names:

```json
{
  "num_emails": 79429,
  "elapsed_time_serial": 45.67,
  "elapsed_time_2_processes": 28.34,
  "elapsed_time_4_processes": 19.87,
  "process_emails_output": "output from process_emails.py script",
  "results_sorted_top_10": [["email@enron.com", 4943], ...],
  "top_5_senders": {"email@enron.com": 3455, ...},
  "top_5_receivers": {"email@enron.com": 2876, ...}
}
```

## Tips and Best Practices

### Performance Optimization
- Use `pathlib.Path` instead of `os.listdir` for file operations
- Handle encoding issues with `windows-1252` encoding
- Monitor memory usage when processing large datasets
- Use appropriate multiprocessing pool sizes

### Data Processing
- Focus on `inbox` and `sent_items` folders only
- Clean email addresses by removing whitespace and special characters
- Handle malformed emails gracefully with try-except blocks

### Debugging Strategies
- Test functions on small subsets before full dataset
- Use print statements to monitor processing progress
- Verify intermediate results before proceeding to next task

## Additional Resources

### Dataset Information
- [Enron Email Dataset](https://www.cs.cmu.edu/~enron/) - Original Carnegie Mellon repository
- [Ethics Article](https://qz.com/work/1546565/the-emails-that-brought-down-enron-still-shape-our-daily-lives/) - Background on dataset implications

### Python Documentation
- [Email Parser](https://docs.python.org/3/library/email.parser.html)
- [Multiprocessing](https://docs.python.org/3/library/multiprocessing.html)
- [Pathlib](https://docs.python.org/3/library/pathlib.html)
- [Functools Reduce](https://docs.python.org/3/library/functools.html#functools.reduce)