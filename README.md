Bill Split
Bill Split divides a shared expense equally and shows who owes whom. Enter what each person already paid, and the app calculates the transfers needed to settle the group’s bill.
Run locally
Save the complete HTML source as index.html and open it in a browser with JavaScript enabled. The HTML, CSS, and JavaScript live in one file. There are no dependencies to install or build commands to run.
Split a bill
1. Enter a whole number of people, starting at two.
2. Choose INR (₹), USD ($), EUR (€), or GBP (£) and click Next. Use the same currency for every amount. The selector changes the displayed symbol and performs no conversion.
3. Enter each person’s name and the amount they paid. A blank name defaults to Person 1, Person 2, and so on. A blank amount counts as zero.
4. Click Calculate Split to see the equal share and suggested payments. If everyone paid their share, the payment list is empty.
Edit the amounts and calculate again to correct an entry. Reload the page to start over with a different group size or currency. The app keeps no saved history and sends no payments.
Example
Three friends spend ₹1,200 on dinner. Each person’s share is ₹400.
Person	Already paid	Balance
Yug	₹900	Receives ₹500
Asha	₹300	Owes ₹100
Dev	₹0	Owes ₹400
Asha pays Yug ₹100 and Dev pays Yug ₹400. Yug’s final cost is ₹900 − ₹500 = ₹400, the same as everyone else’s.
How the calculation works
createUserInputs() builds a pair of fields for each person. calculateSplit() divides the total paid by the group size, then subtracts that share from each person’s contribution.

A negative balance means the person owes money. A positive balance means they should receive money. The algorithm scans both groups in input order. At each step, it transfers the smaller of the amount owed and the amount due, updates both balances, and moves past anyone who has settled. This approach can produce more transfers than the minimum possible.
Known limitations
- Rounding — The app rounds each displayed amount independently to two decimal places. Splitting ₹100 three ways, for example, displays ₹33.33 each and leaves one paisa unallocated in the displayed shares.
- Input validation — The app accepts fractional group sizes and negative payments. Use a whole group size and nonnegative amounts.
- Name handling — The results insert names directly into HTML. Before accepting untrusted input, render names with textContent so the browser treats them as plain text.
Author
Yug Patel
