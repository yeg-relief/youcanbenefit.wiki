Each program is filtered based on **queries**. For example, you may qualify for a **program** if you satisfy the "low income" **query** and also the "has children" **query**. Let's take a look at an example.

## Example
The City of Edmonton has a program called Leisure Access Program that citizens can qualify for. We have an info page on it [here](https://www.edmonton.ca/programs_services/leisure-access-program.aspx). The primary way citizens can qualify for LAP is based on their income level.

<img src="https://i.imgur.com/aEKPFq6.png" width=600/>

For now we will take into consideration only the household income for Monthly Pass ignoring the middle column. We will add queries to YCB to allow our screener questions to qualify the correct applicants for this program. First, if you aren't already logged in as admin, click the lock in the top right corner and log in. You will now see the admin bar.

<img src="https://i.imgur.com/Bkq8xgE.png" width=400/>

Select programs. For this example, we will assume you already have a program setup. If not, please see the programs wiki page. Click the edit icon (a little pencil) on the program you would like to add queries to.

<img src="https://i.imgur.com/DVyHVCC.png" width=400/>

Click the edit program queries button near the top.

<img src="https://i.imgur.com/NnnJsc1.png" />

In this case, we have a couple queries already created. If you don't have any, that's okay. We're going to add some new queries. Remember the table shown previously? We're going to create a query that allows a single person with no kids to get access to the Leisure Access Program. Click the new query button. Then click the new condition button. 

On the left side are keys. If you're interested in learning more about these, please see the keys page. On the right are values. Select children to be false.

<img src="https://i.imgur.com/1JRvAzf.png" width=300/>

Next, add spouse is false and grossincome is <= 31673. Finally, click the save button.

Congratulations! We have successfully allowed single applicants to qualify for the leisure access program.