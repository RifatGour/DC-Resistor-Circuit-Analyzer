# DC Resistor Circuit Analyzer

A Python-based Object-Oriented Programming (OOP) project that analyzes DC electrical circuits containing resistors connected in series or parallel.

The program calculates equivalent resistance, total circuit current, individual resistor voltage drops, branch currents, and power dissipation using Ohm's Law and basic electrical principles.

## Features

- **Resistor Class:** Represents individual resistors with configurable resistance values and optional names.
- **Circuit Class:** Models DC circuits with a specified voltage and connection type.
- **Component Management:** Allows users to add multiple resistor objects to a circuit.
- **Equivalent Resistance:** Calculates total resistance for both series and parallel configurations.
- **Ohm's Law:** Calculates total circuit current using voltage and equivalent resistance.
- **Component-Level Analysis:** Determines individual resistor voltage drops, currents, and power dissipation.
- **Power Analysis:** Calculates total circuit power consumption.
- **Readable Output:** Provides formatted circuit summaries using Python's `__str__()` method.

## Technologies Used

- Python 3
- Object-Oriented Programming (OOP)
- Basic Electrical Circuit Theory

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/YOUR-USERNAME/dc-resistor-circuit-analyzer.git
   ```

2. Navigate to the project directory:

   ```bash
   cd dc-resistor-circuit-analyzer
   ```

3. Run the program:

   ```bash
   python main.py
   ```

No external Python libraries are required.

## Electrical Concepts & Formulas

### 1. Series Circuit

In a series circuit, the total resistance is the sum of all individual resistances.

**Equivalent Resistance:**

Req = R1 + R2 + R3 + ...

**Current:**

I = V / Req

The same current flows through every resistor.

**Voltage Drop:**

Vi = I × Ri

### 2. Parallel Circuit

In a parallel circuit, the reciprocal of equivalent resistance is the sum of the reciprocals of individual resistances.

**Equivalent Resistance:**

1 / Req = 1 / R1 + 1 / R2 + ...

**Current:**

I = V / Req

Each branch receives the same voltage as the source.

**Branch Current:**

Ii = V / Ri

### 3. Power Dissipation

The power dissipated by each resistor is calculated using:

Pi = Vi × Ii

**Total Circuit Power:**

Ptotal = V × Itotal

## Example Verification

### Series Circuit

Input:
- Supply Voltage: 12 V
- Resistor R1: 4 Ω
- Resistor R2: 2 Ω

Expected Results:

| Parameter | Result |
|---|---:|
| Total Resistance | 6.00 Ω |
| Total Current | 2.00 A |
| R1 Voltage Drop | 8.00 V |
| R2 Voltage Drop | 4.00 V |

### Parallel Circuit

Input:
- Supply Voltage: 12 V
- Resistor R1: 4 Ω
- Resistor R2: 4 Ω

Expected Results:

| Parameter | Result |
|---|---:|
| Total Resistance | 2.00 Ω |
| Total Current | 6.00 A |
| R1 Branch Current | 3.00 A |
| R2 Branch Current | 3.00 A |

## Input Validation

The Resistor class validates resistance values and raises a `ValueError` when resistance is zero or negative.

## Project Structure

```text
dc-resistor-circuit-analyzer/
│
├── main.py
└── README.md
```

## Future Improvements

- Add support for mixed series-parallel circuits.
- Introduce interactive user input for circuit configuration.
- Add circuit visualization using diagrams.
- Support more complex electrical circuit analysis.

## What I Learned

Through this project, I gained practical experience in:

- Understanding and implementing Object-Oriented Programming (OOP) concepts using Python classes and objects.
- Designing classes with constructors (`__init__`) and instance attributes.
- Using methods to organize circuit calculations and manage resistor components.
- Applying Ohm's Law to calculate voltage, current, and resistance in DC circuits.
- Understanding the differences between series and parallel resistor configurations.
- Implementing mathematical formulas to calculate equivalent resistance and power dissipation.
- Using `ValueError` for input validation and handling invalid resistance values.
- Overriding the `__str__()` method to create readable representations of Python objects.
- Connecting programming concepts with practical applications of electrical circuit theory.

## License

This project is available under the MIT License.