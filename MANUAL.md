# Manual: the training lab workbook, sheet by sheet

> **Practice only.** There is no guarantee that this file works or that it is correct. Do not use it for real tax returns.
> All the numbers belong to Mireille, a fictional driver in Laval. See the [README](README.md).

**One rule for the whole workbook: you type in the yellow cells. The other cells calculate by themselves.**

| | Sheet | | Sheet |
|---|---|---|---|
| 1 | [Start](#1-start) | 7 | [Vehicle Log](#7-vehicle-log) |
| 2 | [Rates](#2-rates) | 8 | [Vehicle & CCA](#8-vehicle--cca) |
| 3 | [Taxi Sales](#3-taxi-sales) | 9 | [Dues](#9-dues) |
| 4 | [Platform 1](#4-platform-1) | 10 | [GST-QST Return](#10-gst-qst-return) |
| 5 | [Platform 2](#5-platform-2) | 11 | [Year-End Summary](#11-year-end-summary) |
| 6 | [Expenses](#6-expenses) | 12 | [Checks](#12-checks) |

## Before you start

1. [Download the file](../../releases/latest/download/TRAINING-LAB-ONLY-Taxi-Uber-Lyft-2026.xlsx) and open it in Microsoft Excel. The check boxes need Excel for Microsoft 365.
2. If Excel shows a yellow bar at the top, the file is in Protected View. You can only read it there. To practise, click **Enable Editing**.
3. Save a copy with a new name. Practise in the copy.

## 1. Start

Here you say how the driver works. You also see the whole year on one page.

1. In section 1, tick what the driver does: taxi, platform 1, platform 2.
2. Look at the column "In the system?". A ticked line says **YES - counted**.
3. In section 2, type the name, the city and the date of the first trip.
4. Read section 3. The sales are $75,221.31 with GST. The net business income is $45,382.57.

**Try it:** remove the tick of Lyft. The net business income changes to $38,904.22. Tick Lyft again.

![The Start sheet in Microsoft Excel](images/01-start.png)

## 2. Rates

All the rates are here, in one place. Each rate has a name, for example `r_gst`. The formulas use the name, not the number.

1. Read the name, the rate and the official source of each line.
2. When a rate changes, you change it once, here. All the sheets follow.

**In short:** never type a tax rate inside a formula.

![The Rates sheet in Microsoft Excel](images/02-rates.png)

## 3. Taxi Sales

One line is one week of taxi work. The numbers come from the weekly summary of the taxi billing app (SRS).

1. Type the week, the trips, the subtotal, the two taxes, the total and the tips.
2. Look at the last column. **OK** means that the subtotal and the taxes give the total.

![The Taxi Sales sheet in Microsoft Excel](images/03-taxi.png)

The total is at the bottom. The headings stay at the top when you scroll (Freeze Panes).
In the year there are 1,798 taxi trips and $42,484.77 of sales before tax.

![The total line of the Taxi Sales sheet in Microsoft Excel](images/04-taxi-end.png)

## 4. Platform 1

One line is one weekly statement from Uber.

1. Copy the numbers of the statement into the yellow cells.
2. The Check column makes two tests with `AND`. One test is for the money. One test is for the taxes.
3. If one number is wrong, the line says **CHECK**.

![The Platform 1 sheet in Microsoft Excel](images/05-platform1.png)

## 5. Platform 2

This sheet works like Platform 1. It is for the weekly statements from Lyft. Mireille starts with Lyft in March.

![The Platform 2 sheet in Microsoft Excel](images/06-platform2.png)

**Find an error in a long list:** use a filter on the Check column. Show only **CHECK**.

![The total line of the Platform 2 sheet in Microsoft Excel](images/07-platform2-end.png)

## 6. Expenses

One line is one receipt.

1. Type the date, the supplier and the total paid, with the taxes.
2. Click the category cell. Click the small arrow and choose from the list.
3. Always use a category from the list. The Year-End Summary adds the receipts by category.

![The Expenses sheet in Microsoft Excel, with a category cell selected](images/08-expenses.png)

## 7. Vehicle Log

One line is one month. Type the odometer at the start and at the end, and the business kilometres.
The sheet calculates the business use of the car. For the year it is **87.25%**.

![The Vehicle Log sheet in Microsoft Excel](images/09-log.png)

## 8. Vehicle & CCA

CCA means capital cost allowance. The cost of the car becomes an expense in small parts, year after year.

1. Type the price and the taxes of the car and of the taxi equipment.
2. The `IF` formula looks at the business use. It is more than 50%, so the GST and the QST of the car come back.
3. Read the line "CCA you claim". For the car it is $11,296.13.

![The Vehicle and CCA sheet in Microsoft Excel](images/10-cca.png)

## 9. Dues

There are dues of $0.90 on each taxi trip.
The sheet multiplies: 1,798 trips x $0.90 = **$1,618.20**.
The platforms file and pay the dues of their own trips.

![The Dues sheet in Microsoft Excel](images/11-dues.png)

## 10. GST-QST Return

This sheet uses the Quick Method. Read it from top to bottom.

1. Add all the sales with the tax.
2. Multiply by the Quick Method rate.
3. Subtract the 1% credit, the taxes of the car and equipment, and the amount that the platforms already paid.
4. Read the balance: GST **$453.07** and QST **$777.43**.

The last column shows the line of the return.

![The GST-QST Return sheet in Microsoft Excel](images/12-return.png)

## 11. Year-End Summary

This sheet puts the year together: income - expenses = net business income.

$76,112.56 - $30,729.99 = **$45,382.57**

The columns on the right show the lines of the forms T2125 (Canada) and TP-80 (Québec).

![The Year-End Summary sheet in Microsoft Excel](images/13-summary.png)

## 12. Checks

- **Test 1** calculates four official examples of Revenu Québec again. It compares the answers.
- **Test 2** compares your workbook with the answer key of the course. `INDEX` and `MATCH` find the right line of the key for your ticks.

If you change the numbers of Mireille, test 2 says WRONG. That is normal, because the key is only for her numbers.

![The Checks sheet in Microsoft Excel](images/14-checks.png)

---

Pictures of Microsoft Excel are used with permission from Microsoft. This course is independent of Microsoft.
