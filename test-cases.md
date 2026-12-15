# Bug-hunt shop: test cases

| Test | Steps | Expected | Actual | Pass? |
|---|---|---|---|---|
| T1 | Read every item name on the product list | All names spelled correctly | "Notbook" is misspelled, should be "Notebook" | ✗ |
| T2 | Click Add on Notebook | "Notebook ¥12" in the order; Total ¥12 | Order shows "Notebook ¥12", Total ¥12, but the product list says "Notbook" | ✗ |
| T3 | Click Add on Pens (3) | Total goes up by ¥6 | Order shows "Pens (3) ¥60", Total ¥60. Product list says ¥6 | ✗ |
| T4 | Compare Printing on the product list with the order | Same price in both places | Product list shows ¥51, order shows ¥15 | ✗ |
| T5 | Add an item, choose a time, leave name empty, Place order | A message asks for your name | No message asks for a name. Order placed: "Thanks ! Order #536 will be ready at 12:00." | ✗ |
| T6 | Open the Pick-up time list | Only times when the shop is open (8:30 to 17:30) | Options: 12:00, 12:15, 12:30, 12:45, 18:00. 18:00 is after closing. No morning or afternoon times | ✗ |
| T7 | Click Add on Ruler twice | Ruler appears once with quantity 2, or Total ¥16 | Nothing happens. Order still shows "Nothing added yet", Total ¥0 | ✗ |
| T8 | Click Place order with nothing added and no time chosen | A message says the order is empty | Browser shows "请在列表中选择项目。" on Pick-up time. Nothing about the empty order, and the message is in Chinese | ✗ |