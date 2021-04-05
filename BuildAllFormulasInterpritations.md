```
    let BuildAllFormulasInterpritations formulaCalcList =
        let vars = 
            formulaCalcList
                |> List.filter
                (function 
                    |Formula.Var(_) -> true
                    | _ -> false
                )
        let data = List.init vars.Length (fun _ -> [ true; false ])
        cartList data
```

## Example

Input:

Output:

## Usage

`let formulaInterpritations = BuildAllFormulasInterpritations formulas`