```
    let rec BuildFormulaCalcList formula =
        match formula with
        | Var(n) -> [Var(n)]
        | Disj(n, m) -> [formula] @ BuildFormulaCalcList(n) @ BuildFormulaCalcList(m)
        | Conj(n, m) -> [formula] @ BuildFormulaCalcList(n) @ BuildFormulaCalcList(m)
        | Neg(n) -> [formula] @ BuildFormulaCalcList(n)
        | Bic(n, m) -> [formula] @ BuildFormulaCalcList(n) @ BuildFormulaCalcList(m)
        | Impl(n, m) -> [formula] @ BuildFormulaCalcList(n) @ BuildFormulaCalcList(m)
        | _ -> [ formula ]
```

## Example

Input:

Output:

## Usage

```
```