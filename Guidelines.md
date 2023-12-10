### Expenses page
After starting the application, Expenses page will be displayed.
![img_2](https://github.com/yehor96/budget-app/assets/48737037/295003d6-a5b4-4f7f-b48f-ec75217390a6)

It contains the following functionality:
- Header with buttons that allow switching between two main pages or going to Swagger UI page
- Dates navigation bar that allows jumping through calendar
- Table that contains expenses for selected month spread across specific categories (which can be created by the user)
- Small table with total expenses for selected month

#### Detailed expense modals
![img_4](https://github.com/yehor96/budget-app/assets/48737037/bdeb277e-f1aa-4abb-bf71-c3ebdeb9c292)

Click on any cell with expense value and you will see a modal window with detailed view expenses for selected date and category. Here it is possible to edit, delete and add new expense by clicking a corresponding button. When editing or adding expenses, you will be forwarded to another modal window.
![img_5](https://github.com/yehor96/budget-app/assets/48737037/3aaff869-1477-4a1e-adc0-d0a06d65ddcd)

### Planning page
After switching to Planning page, you will see information about incomes, storage, current balance and estimations of balance and expenses for the future.

![img_6](https://github.com/yehor96/budget-app/assets/48737037/b35ad563-ef71-4fb1-8413-5f97fe80b023)

#### Income Sources
Income Sources section allows specifying each existing source one by one while specifying name, value and currency (total income is calculated in USD).

![img_7](https://github.com/yehor96/budget-app/assets/48737037/762a59bb-55cf-408a-a4d3-afdccbd039fc)

#### Storage
Storage section is used to display a set of items saved as a record for a particular date. Record for the latest date is always displayed. Every new created record should be saved for the new date with ability to specify multiple storage items.

![img_8](https://github.com/yehor96/budget-app/assets/48737037/c3d970c8-d736-41e0-8f37-cff295a43d96)

#### Balance

Planning page also contains information about current balance. Balance also specified in the form of records for the latest date. It also contains Balance Estimates which are a prediction of future balance considering planned incomes and expenses.

![img_9](https://github.com/yehor96/budget-app/assets/48737037/2d20b36b-2072-47a7-baca-cb96cb46d58f)

#### Estimated Expenses
The last section contains information about estimated expenses that are expected to happen on average for every week of the month.

![img_10](https://github.com/yehor96/budget-app/assets/48737037/c82874a7-fe24-4fb9-bb7b-bfede6b13a80)

### Swagger UI

A large part of existing functionality has not been added to UI and can only be used via API. Example of such functionality:
- Creating new categories of expenses (**Category Controller**)
- Creating tags which allow marking any expenses with a unique tag that can later be searched for (**Tag Controller**)
- Settings of the application can only be changed through API (**Settings Controller**)
- Ability to get a detailed statistics of users expenses for a selected month or a period of months (**Statistics Controller**)

![image](https://github.com/yehor96/budget-app/assets/48737037/8df41048-bf77-4932-8a61-25f14111ad30)

Swagger UI can be accessed by clicking on API button in the header of the application or by going to <main_url>/swagger