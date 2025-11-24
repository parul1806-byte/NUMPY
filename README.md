# 🔢 NumPy - Complete Practice Repository

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![NumPy](https://img.shields.io/badge/NumPy-1.24+-orange.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)
![Practice Problems](https://img.shields.io/badge/Problems-60+-red.svg)

## 📌 Table of Contents
- [About](#about)
- [Installation](#installation)
- [Repository Structure](#repository-structure)
- [Topics Covered](#topics-covered)
- [Practice Problems](#practice-problems)
- [Usage Examples](#usage-examples)
- [Learning Path](#learning-path)
- [Resources](#resources)
- [Contributing](#contributing)
- [Contact](#contact)

## 📖 About

Welcome to my **NumPy Complete Practice Repository**! This is a curated collection of **60+ NumPy practice exercises** designed to build skills from beginner to advanced level.

This repository covers:
- ✅ Array creation and manipulation
- ✅ Indexing and slicing techniques
- ✅ Broadcasting operations
- ✅ Matrix operations
- ✅ Random number generation
- ✅ Boolean masking
- ✅ Reshaping and transformations
- ✅ Numerical computations

**Part of my Data Science Journey** 🚀

## 🚀 Installation

### Prerequisites
```bash
Python 3.8 or higher
```

### Install NumPy
```bash
pip install numpy jupyter
```

### Clone This Repository
```bash
git clone https://github.com/parul1806-byte/NUMPY.git
cd NUMPY
```

## 📂 Repository Structure
```
NUMPY/
│
├── array.ipynb
│   └── Array creation, types, and basic operations
│
├── Slicing & Indexing.ipynb
│   └── Array indexing, slicing, and selection techniques
│
├── arithmetic.ipynb
│   └── Mathematical operations and computations
│
├── numpy_iteration_views_split_sort_reshape_prac...
│   └── Advanced operations and transformations
│
├── README.md
│   └── Project documentation
│
└── requirements.txt
    └── Dependencies
```

## 📚 Topics Covered

### 1️⃣ Array Basics
- Creating NumPy arrays from lists, tuples, and ranges
- Array attributes (shape, size, dtype, ndim)
- Array types (1D, 2D, 3D, and multi-dimensional)
- Special arrays (zeros, ones, empty, eye, identity)
- Array data types and type conversion

### 2️⃣ Indexing & Slicing
- Positive and negative indexing
- Single and multi-dimensional slicing
- Fancy indexing with arrays
- Boolean indexing and masking
- Conditional selection
- Using `np.where()` for conditional operations

### 3️⃣ Arithmetic Operations
- Element-wise operations (+, -, *, /, **, %)
- Broadcasting rules and applications
- Mathematical functions (sqrt, exp, log, sin, cos)
- Aggregation functions (sum, mean, std, min, max)
- Universal functions (ufuncs)
- Matrix multiplication (dot, matmul, @)

### 4️⃣ Advanced Operations
- **Iteration**: Looping through arrays efficiently
- **Views vs Copies**: Understanding memory management
- **Splitting**: Split arrays into sub-arrays (hsplit, vsplit, array_split)
- **Sorting**: Sort arrays along different axes
- **Reshaping**: Change array dimensions without changing data
- **Stacking**: Combine arrays (vstack, hstack, dstack)
- **Flattening**: Convert multi-dimensional to 1D (flatten, ravel)

### 5️⃣ Random Numbers & Boolean Masks
- Generating random integers and floats
- Random sampling and distributions
- Setting random seeds for reproducibility
- Creating boolean masks
- Applying conditions to filter data
- Replacing values based on conditions

### 6️⃣ Matrix Operations
- Matrix creation and manipulation
- Transpose and inverse
- Determinant and eigenvalues
- Matrix multiplication
- Linear algebra operations

## 🧩 Practice Problems

### Problem Categories (60+ Exercises)

#### Beginner Level (20 Problems)
- ✅ Create arrays with different methods
- ✅ Access and modify array elements
- ✅ Perform basic arithmetic operations
- ✅ Use simple indexing and slicing
- ✅ Apply aggregation functions

#### Intermediate Level (25 Problems)
- ✅ Advanced slicing techniques
- ✅ Boolean indexing and masking
- ✅ Broadcasting operations
- ✅ Reshaping and transforming arrays
- ✅ Sorting and searching
- ✅ Random number generation

#### Advanced Level (15+ Problems)
- ✅ Complex matrix operations
- ✅ Vectorization for performance
- ✅ Memory-efficient operations
- ✅ Views vs copies understanding
- ✅ Multi-dimensional operations
- ✅ Real-world numerical computations

## 💡 Usage Examples

### Example 1: Array Creation
```python
import numpy as np

# Create arrays
arr1 = np.array([1, 2, 3, 4, 5])
arr2 = np.arange(0, 10, 2)
arr3 = np.linspace(0, 1, 5)
zeros = np.zeros((3, 3))
ones = np.ones((2, 4))
identity = np.eye(4)

print("Array from list:", arr1)
print("Range array:", arr2)
print("Linear space:", arr3)
```

### Example 2: Indexing & Slicing
```python
# 2D array slicing
arr = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])

# Get specific element
element = arr[1, 2]  # 6

# Slice rows and columns
subset = arr[0:2, 1:]  # [[2, 3], [5, 6]]

# Boolean indexing
filtered = arr[arr > 5]  # [6, 7, 8, 9]
```

### Example 3: Array Operations
```python
# Element-wise operations
a = np.array([1, 2, 3, 4])
b = np.array([10, 20, 30, 40])

addition = a + b      # [11, 22, 33, 44]
multiplication = a * b # [10, 40, 90, 160]
power = a ** 2        # [1, 4, 9, 16]

# Aggregation
total = np.sum(a)     # 10
average = np.mean(a)  # 2.5
maximum = np.max(a)   # 4
```

### Example 4: Reshaping & Transformations
```python
# Reshape array
arr = np.arange(12)
reshaped = arr.reshape(3, 4)

# Transpose
transposed = reshaped.T

# Flatten
flattened = reshaped.flatten()

# Split array
split_arrays = np.array_split(arr, 3)
```

### Example 5: Boolean Masking
```python
# Create array
data = np.array([10, 25, 30, 15, 40, 5])

# Boolean mask
mask = data > 20
filtered_data = data[mask]  # [25, 30, 40]

# Replace values
data[data < 15] = 0  # [10, 25, 30, 15, 40, 0]

# Using np.where
result = np.where(data > 20, 'High', 'Low')
```

## 📊 Current Progress

- [x] Array Creation & Basics ✅
- [x] Indexing & Slicing ✅
- [x] Arithmetic Operations ✅
- [x] Advanced Transformations ✅
- [x] 60+ Practice Problems ✅
- [ ] Performance Optimization (Coming Soon) 🔄
- [ ] Linear Algebra Deep Dive (Coming Soon) 🔄

**Problems Completed:** 60+ / 100+ Target 🎯

## 🛠️ Technologies Used

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

## 🎯 Learning Path

### Week 1: Foundations
- ✅ Array creation methods
- ✅ Array attributes and types
- ✅ Basic operations

### Week 2: Indexing Mastery
- ✅ All indexing techniques
- ✅ Slicing operations
- ✅ Boolean masking

### Week 3: Operations
- ✅ Arithmetic operations
- ✅ Broadcasting
- ✅ Mathematical functions

### Week 4: Advanced Topics
- ✅ Reshaping and transformations
- ✅ Splitting and stacking
- ✅ Views vs copies

## 📖 Resources

### Official Documentation
- [NumPy Official Documentation](https://numpy.org/doc/)
- [NumPy User Guide](https://numpy.org/doc/stable/user/index.html)
- [NumPy API Reference](https://numpy.org/doc/stable/reference/index.html)

### Recommended Learning
- [NumPy Quickstart Tutorial](https://numpy.org/doc/stable/user/quickstart.html)
- [NumPy for MATLAB Users](https://numpy.org/doc/stable/user/numpy-for-matlab-users.html)
- [From Python to NumPy](https://www.labri.fr/perso/nrougier/from-python-to-numpy/)

### Practice Platforms
- [HackerRank NumPy](https://www.hackerrank.com/domains/python?filters%5Bsubdomains%5D%5B%5D=numpy)
- [LeetCode Array Problems](https://leetcode.com/tag/array/)
- [Kaggle Learn](https://www.kaggle.com/learn)

## 💡 Key Concepts Learned

### Memory Efficiency
```python
# Views vs Copies
view = arr[:]        # View - no copy
copy = arr.copy()    # Copy - new memory
```

### Broadcasting
```python
# Broadcasting example
a = np.array([[1], [2], [3]])  # (3, 1)
b = np.array([10, 20, 30])     # (3,)
result = a + b  # Broadcasting works!
```

### Vectorization
```python
# Instead of loops
result = []
for x in arr:
    result.append(x ** 2)

# Use vectorization
result = arr ** 2  # Much faster!
```

## 🤝 Contributing

Contributions are welcome! You can help by:
- ➕ Adding new practice problems
- 🐛 Reporting bugs or issues
- 📝 Improving documentation
- 💡 Suggesting new topics
- ✨ Sharing your solutions

### How to Contribute
1. Fork the repository
2. Create a new branch (`git checkout -b feature/new-problem`)
3. Commit your changes (`git commit -m 'Add new problem set'`)
4. Push to the branch (`git push origin feature/new-problem`)
5. Open a Pull Request

## 🌟 Show Your Support

If this repository helped you:
- ⭐ **Star** this repository
- 🍴 **Fork** it for your practice
- 📢 **Share** with fellow learners
- 💬 **Open issues** for discussions

## 📈 Repository Stats

![GitHub stars](https://img.shields.io/github/stars/parul1806-byte/NUMPY?style=social)
![GitHub forks](https://img.shields.io/github/forks/parul1806-byte/NUMPY?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/parul1806-byte/NUMPY?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/parul1806-byte/NUMPY)

## 🎓 Skills Developed

✅ Array manipulation and transformations  
✅ Efficient numerical computations  
✅ Memory management understanding  
✅ Vectorization techniques  
✅ Broadcasting operations  
✅ Boolean logic and masking  
✅ Problem-solving with arrays

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📧 Contact

**Parul**
- 💼 LinkedIn: https://www.linkedin.com/in/parul-pal-145ba1306/
- 🐱 GitHub: [@parul1806-byte](https://github.com/parul1806-byte)
- 📧 Email: parulpal7088@gmail.com

## 🙏 Acknowledgments

- Thanks to the NumPy development team
- Inspired by the data science community
- Special thanks to all contributors and learners

## 🚀 Next Steps

After mastering NumPy, explore:
- **Pandas** - Data manipulation and analysis
- **Matplotlib/Seaborn** - Data visualization
- **SciPy** - Scientific computing
- **Scikit-learn** - Machine learning

---

## 📊 Learning Journey

**Started:** November 2025  
**Current Status:** 60+ Problems Completed ✅  
**Next Milestone:** 100 Problems & Advanced Linear Algebra  
**Goal:** Master numerical computing with NumPy

---

<div align="center">

### 🔢 Master NumPy, Master Data Science! 🚀

**Made with ❤️ for the Data Science Community**


[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/parul-pal-145ba1306/)

</div>

---

**⭐ Star this repo if you found it helpful! ⭐**
