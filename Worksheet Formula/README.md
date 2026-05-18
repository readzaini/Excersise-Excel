
Table of Content :
- [WorkSheet Formula](#worksheet-formula)
  - [Task](#task)
    - [1. Goal: Create a formula is cell G7 that can spill through the range G7:H16 and calculate the correct total sales and total costs.](#1-goal-create-a-formula-is-cell-g7-that-can-spill-through-the-range-g7h16-and-calculate-the-correct-total-sales-and-total-costs)
    - [2. Goal: Create formula in cell D7 that will spill down column and add the text prefix "Item # " to each number.](#2-goal-create-formula-in-cell-d7-that-will-spill-down-column-and-add-the-text-prefix-item---to-each-number)
    - [3. Goal : Add call day 1 and day 5](#3-goal--add-call-day-1-and-day-5)
      - [Goal 4: In cell E4, create a formula that will spill to display top 3 call amounts from Day 1 and Day 5:](#goal-4-in-cell-e4-create-a-formula-that-will-spill-to-display-top-3-call-amounts-from-day-1-and-day-5)
    - [Goal 5: In cell E4, Add top 3 call amounts from Day 1 and Day 5:](#goal-5-in-cell-e4-add-top-3-call-amounts-from-day-1-and-day-5)
    - [Goal 6: Goal: Create logical formula in cell G13 that you can copy through range G13:G16. The formula determines whether credit can be extended and runs this AND Logical Test:](#goal-6-goal-create-logical-formula-in-cell-g13-that-you-can-copy-through-range-g13g16-the-formula-determines-whether-credit-can-be-extended-and-runs-this-and-logical-test)
    - [Goal 7 : Create a spilled formula in cell F9. Then copy the formula through to F9:H9. Make Below each product name spill the sales values for that product.](#goal-7--create-a-spilled-formula-in-cell-f9-then-copy-the-formula-through-to-f9h9-make-below-each-product-name-spill-the-sales-values-for-that-product)
    - [Gola 8: Add Data Validation List to cell G10 that will only allow the sales rep](#gola-8-add-data-validation-list-to-cell-g10-that-will-only-allow-the-sales-rep)
    - [Goal 9 : Same as before but the source of sales rep arranged in one column](#goal-9--same-as-before-but-the-source-of-sales-rep-arranged-in-one-column)
  - [Information](#information)




# WorkSheet Formula

In EXCEL, there're many different type of worksheet formula such as 
1. number formula
2. text formula
3. array formula
4. Logical Formula
5. agregate formula
6. lookup formula
7. dinamyc spilled array formula
8. etc
   
In this project, we want to solve several problem using worksheet formula

## Task

### 1. Goal: Create a formula is cell G7 that can spill through the range G7:H16 and calculate the correct total sales and total costs.

To solve this we can use array formula, means that we use range in a formula excel

![alt text](images/6c658cad-aabd-46ba-98c3-b7fde58f6eb4.gif)

### 2. Goal: Create formula in cell D7 that will spill down column and add the text prefix "Item # " to each number.

Answer:

![alt text](images/f65859aa-73a3-40ff-b735-8864eaeb7d26.gif)

Explanation: To concatenate between two items or with string, we can using "&"

### 3. Goal : Add call day 1 and day 5

![alt text](images/6965bfae-fca0-4400-91e0-c02c42c2af90.gif)

Explanation: Excel can use array operation in agregation by write 

```excel
=SUM(C9:C15,G9:G15)
```

Where first argument is column day 1 and second argument is column day 2


#### Goal 4: In cell E4, create a formula that will spill to display top 3 call amounts from Day 1 and Day 5:

Step to solve this problem:

1. Make a list of rank, when we takl about **TOP N** we can make a Sequence of number using SEQUENCE(3)

![alt text](images/ff38f30c-d661-438d-a516-a0ef39a980f0.gif)

2. Make a new column, and excel can use array formula to determine a value rapidly. 

![alt text](images/9fb0e3e9-f4c9-4ed8-b46a-dd22927383fb.gif)

Explanation :

- When we need to find the top N values, we can use the LARGE function.
- The first argument is the array or range of values where we want to find the ranking.
- The second argument is k, which represents the rank position. For example, k = 1 returns the largest value, k = 2 returns the second largest value, and so on.
- We can use the spilled range operator (#) when the input comes from a dynamic array formula. For example, if a SEQUENCE formula spills values into I8:I10, we can refer to the whole spilled range using I8#.
- Therefore, in the LARGE formula, we can use I8# to take the ranking values from the spilled array.

### Goal 5: In cell E4, Add top 3 call amounts from Day 1 and Day 5:

![alt text](images/0cbcc6bc-cfcf-4b85-a96b-c45c5114a78f.gif)

Explanation:
- Same as previous task, we just add SUM Formula to add top three value from day 1 to day 5
- in LARGE second argument, because we work based array, we can create manually array using {} to make array from 1 to 3

### Goal 6: Goal: Create logical formula in cell G13 that you can copy through range G13:G16. The formula determines whether credit can be extended and runs this AND Logical Test:

We can solve this problem using both array method and individual
- AND method

![alt text](images/a6de01cb-b638-482a-90d4-476ef9ce6794.gif)

Explanation : Using dollar sign $ to applying absolute cell refference, because the refference is same cell and we want drag the formula.
  

- spill Array method
  
```excel
=IF((D17:D20>=$D$13)*(E17:E20>=$E$13)*(F17:F20=$F$13),"yes","no")
```

explanation : in array method, * represent AND logical operator and each of criteria writing inside ()


### Goal 7 : Create a spilled formula in cell F9. Then copy the formula through to F9:H9. Make Below each product name spill the sales values for that product.

Step to solve this Problem

1. Using Filter if we face a problem " Show only based each value/criteria"

![alt text](images/4f765d2e-0740-4e6c-9e02-d56298b72304.gif)

Explanation :
- the first argument FILTER is a array that we want to show based each value
- Second argument is criteria of filtering
- we use absolute referrence $ so when we drag the formula, the refference still same
- Using header cell as criteria

2. Applying conditional formatting

![alt text](images/804340a2-8aa8-4ade-8927-971c1d2735cb.gif)

explanation : We remove locking cell refference so the conditional formatting can flexible relative to its location using fn + f4


### Gola 8: Add Data Validation List to cell G10 that will only allow the sales rep



To solve this problem :

1. Add data validation list (or dropdown)

![alt text](images/d43479aa-26e0-4e6f-8823-d65b5101e665.gif)

2. Determine total sales based value in dropdown list

    Because the header source is horizontal (1 row) not in 1 column, we can't use SUMIF. So we must search all sales based value in dropdown list and then SUM it. To searching all value we can use XLOOKUP and SUM it after that

![alt text](images/c1467e42-4afc-4197-80f8-e67e3553a536.gif)

Explanation
- the first argument in XLOOKUP is lookup_value (single value)
- Second argument is lookup_array
- and third argument is source of value will be return if match. Can return single value or array.
- etc argument like condition if not found and match type (exatch match (default) or aproximately)



### Goal 9 : Same as before but the source of sales rep arranged in one column

![alt text](images/image.png)

In this task, we can use SUMIFS, But before that we need to find unique value from sales rep column

![alt text](images/6d687ef3-0c69-4dd2-835d-77d6ac667647.gif)

And then add data validation based UNIQUE vlaues. And the last step we use SUMIFS

![alt text](images/075f5f13-8de0-4617-934c-99d2d1c32eda.gif)

Argument in SUMIFS
- First argument is return array if criteria is matching
- second argument is criteria_range for source
- third argument single value (criteria_value)


## Information

You can open the woorksheet_formula_exercise.xlsx for detailed solutions and practice