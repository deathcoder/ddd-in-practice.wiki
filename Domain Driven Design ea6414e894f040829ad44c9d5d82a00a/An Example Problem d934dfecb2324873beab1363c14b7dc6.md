# An Example Problem

# The Snack Machines and ATM Problem

**We will need to a build a Snack Machine and an ATM and move the accumulated cash from ATMs to Snack Machines**

![Screenshot 2022-05-05 at 13.35.35.png](An%20Example%20Problem%20d934dfecb2324873beab1363c14b7dc6/Screenshot_2022-05-05_at_13.35.35.png)

### ✅ Business Logic

- Rules to follow when taking money in
- Returning change
- Selling products

### ❌ Low Level Implementation Details

We won’t pay attention to low level details such as

- how to recognise notes and coins
- how the products are dispensed physically

# Building a Snack Machine

**The Snack Machine (Duh!)**

![Screenshot 2022-05-05 at 12.56.29.png](An%20Example%20Problem%20d934dfecb2324873beab1363c14b7dc6/Screenshot_2022-05-05_at_12.56.29.png)

**The End Result UI**

![Screenshot 2022-05-05 at 12.49.24.png](An%20Example%20Problem%20d934dfecb2324873beab1363c14b7dc6/Screenshot_2022-05-05_at_12.49.24.png)

## Snack Machine Problem Introduction

Our task is to model the Snack Machine so that it can sell snacks in exchange for cash

### Snack Machines Requirements

- Has 3 slot for snacks
- Keep track of the number of available snacks
- Keep track of the inserted money
- Operates pennies, 10 cents, quarters, 1$, 5$ and 20$ dollar notes
- Insert money into the Machine
- Return the money back
- Buy a snack and get back change

# Building an ATM

![Screenshot 2022-05-05 at 13.25.54.png](An%20Example%20Problem%20d934dfecb2324873beab1363c14b7dc6/Screenshot_2022-05-05_at_13.25.54.png)

## ATM Problem Introduction

Our task is to model the work of an ATM, Here a User can withdraw some cash from the bank account with a small fee

### ATM Requirements

- Keep track of available notes and coins
- Allow money withdrawal

[The First Bounded Context](An%20Example%20Problem%20d934dfecb2324873beab1363c14b7dc6/The%20First%20Bounded%20Context%2054653c7764864d11ada37c27542a2afe.md)