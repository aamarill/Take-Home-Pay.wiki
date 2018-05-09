# Summary
This page describes every model in detail.

# User Model
The `User` model is a [[Devise|https://github.com/plataformatec/devise]] model. And, each user has many statements.

## Methods
This model does not have any methods.

# Statement Model
Each `Statement` has the data and methods needed to calculate the take-home pay.
Each `Statement` belongs to a single user. 

## Methods
### regular_pay
### overtime_pay
### gross_pay
### non_taxable_wages
### tax_deferred_wages
### taxable_wages
### medicare_deduction
### fers_deduction
### state_tax
### oasdi_deduction
### federal_tax
### tsp_contribution
### roth_tsp_contribution
### summed_deductions
### take_home_pay
### check_for_nil_values

