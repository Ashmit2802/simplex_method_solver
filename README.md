A robust, from-scratch implementation of the Simplex Algorithm for solving Linear Programming (LP) problems. This project was developed to explore numerical optimization and the mathematical foundations of Operations Research.

🚀 Features
1. Standard Form Conversion: Automatically handles constraints and objective functions.

2. Comprehensive Edge Case Handling:

3. Degeneracy: Implements rules to prevent cycling during pivot operations.

4. Unboundedness: Detects when the feasible region is open in the direction of optimization.

5. Infeasibility: Identifies when no solution satisfies the given constraints.

6. Standard Libraries Only: Built using NumPy for matrix operations to ensure high performance without heavy dependencies.

🛠️ Technical Implementation
The solver utilizes a tabular approach to the Simplex method. It performs iterative pivoting to navigate the vertices of the feasible polytype until an optimal solution is reached or a special case is triggered.
