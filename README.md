# CLC-DE: Coupled Lévy-Convolutional Differential Evolution

## 1. Overview

CLC-DE is an improved Differential Evolution algorithm designed for continuous numerical optimization problems.

The method is suitable for solving bounded continuous optimization problems, especially high-dimensional, non-convex, and multimodal optimization tasks.

This implementation is written in MATLAB.

## 2. File Structure

Place the following files in the same directory:

```text
CLC_DE.m
README.md
```

The main algorithm file is:

```text
CLC_DE.m
```

The helper functions are included inside `CLC_DE.m`, including:

```matlab
cauchyrnd
cauchyinv
Levy
```

Therefore, no additional function files are required in most cases.

## 3. Function Interface

The algorithm can be called as follows:

```matlab
[gbest, gbestval, con] = CLC_DE(fhd, dim, N, Max_Gen, VRmin, VRmax, varargin)
```

## 4. Input Arguments

| Argument   | Description                                                                       |
| ---------- | --------------------------------------------------------------------------------- |
| `fhd`      | Function handle of the objective function                                         |
| `dim`      | Dimension of the optimization problem                                             |
| `N`        | Initial population size                                                           |
| `Max_Gen`  | Maximum number of generations                                                     |
| `VRmin`    | Lower bound of decision variables; it can be a scalar or a vector of length `dim` |
| `VRmax`    | Upper bound of decision variables; it can be a scalar or a vector of length `dim` |
| `varargin` | Optional additional parameters passed to the objective function                   |

## 5. Output Arguments

| Output     | Description                                                                        |
| ---------- | ---------------------------------------------------------------------------------- |
| `gbest`    | Best solution found by the algorithm, returned as a `1 × dim` row vector           |
| `gbestval` | Best objective function value                                                      |
| `con`      | Convergence curve recording the best fitness value during the optimization process |

## 6. Objective Function Format

CLC-DE is designed for minimization problems.

The objective function should support matrix-form input:

```matlab
fitness = fhd(X)
```

where `X` is a `dim × N` matrix. Each column of `X` represents one candidate solution.

The objective function should return a fitness vector:

```matlab
fitness
```

The recommended output size is `1 × N`, where each element corresponds to the objective value of one candidate solution.

For example, the Sphere function can be defined as:

```matlab
function fitness = sphere_func(X)
    fitness = sum(X.^2, 1);
end
```

## 7. Basic Usage Example

### 7.1 Create a Test Function

Create a file named `sphere_func.m`:

```matlab
function fitness = sphere_func(X)
    fitness = sum(X.^2, 1);
end
```

### 7.2 Run CLC-DE

Create a script named `main.m`:

```matlab
clc;
clear;
close all;

% Add current directory
addpath(pwd);

% Parameter settings
dim = 30;          % Problem dimension
N = 100;           % Initial population size
Max_Gen = 1000;    % Maximum number of generations
VRmin = -100;      % Lower bound
VRmax = 100;       % Upper bound

% Run CLC-DE
[gbest, gbestval, con] = CLC_DE(@sphere_func, dim, N, Max_Gen, VRmin, VRmax);

% Display results
disp('Best solution:');
disp(gbest);

disp('Best fitness value:');
disp(gbestval);

% Plot convergence curve
figure;
semilogy(con, 'LineWidth', 1.5);
xlabel('Iteration');
ylabel('Best Fitness Value');
title('Convergence Curve of CLC-DE');
grid on;
```

After running `main.m`, the best solution, the best fitness value, and the convergence curve will be obtained.

## 8. Example with Additional Objective Function Parameters

If the objective function requires additional parameters, they can be passed through `varargin`.

For example, create a shifted Sphere function named `shifted_sphere.m`:

```matlab
function fitness = shifted_sphere(X, shift)
    fitness = sum((X - shift(:)).^2, 1);
end
```

Then call CLC-DE as follows:

```matlab
clc;
clear;
close all;

dim = 30;
N = 100;
Max_Gen = 1000;
VRmin = -100;
VRmax = 100;

shift = ones(dim, 1) * 5;

[gbest, gbestval, con] = CLC_DE(@shifted_sphere, dim, N, Max_Gen, VRmin, VRmax, shift);

disp('Best fitness value:');
disp(gbestval);
```

## 9. Boundary Settings

If all decision variables have the same lower and upper bounds, scalar bounds can be used:

```matlab
VRmin = -100;
VRmax = 100;
```

If different variables have different bounds, vector bounds can be used:

```matlab
VRmin = [-10; -50; -100];
VRmax = [10; 50; 100];
dim = 3;
```

In this case, the lengths of `VRmin` and `VRmax` must be consistent with `dim`.

## 10. Main Algorithmic Components

CLC-DE includes the following main components:

### 10.1 Adaptive Parameter Memory

The algorithm maintains historical memories for the scaling factor `F` and crossover rate `CR`. Successful parameters are used to update the memory and guide future parameter generation.

### 10.2 External Archive

An external archive is used to store previously successful solutions. This mechanism helps maintain population diversity and provides additional difference vectors for mutation.

### 10.3 Linear Population Size Reduction

The population size is gradually reduced during the evolutionary process to improve computational efficiency and strengthen exploitation in later generations.

### 10.4 Dynamic Mutation Strategy Allocation

The algorithm dynamically assigns different mutation strategies to individuals according to their improvement status and spatial distribution.

### 10.5 Convolutional Filtering Mutation

A convolution-inspired smoothing operation was introduced to reduce unstable perturbations and guide selected individuals toward more promising search directions.

### 10.6 Coupled Lévy Search

A coupled Lévy perturbation strategy combined with a rotation-like transformation is used to enhance the ability to escape local optima and improve non-axial exploration.

## 11. Recommended Parameter Settings

A typical parameter setting is:

```matlab
dim = 30;
N = 100;
Max_Gen = 1000;
VRmin = -100;
VRmax = 100;
```

For low-dimensional or simple problems, `N` and `Max_Gen` can be reduced.

For high-dimensional or complex multimodal problems, a larger population size or more generations may be used.

The approximate maximum number of function evaluations is:

```matlab
FEsmax = Max_Gen × N
```

Therefore, increasing `N` or `Max_Gen` will increase the computational cost.
