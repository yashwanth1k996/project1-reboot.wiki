Welcome to the project1-reboot wiki!
This project (PROJECT-1) is to create a web application of a books review system. The further part of the project is divided into 3 sections:
1] Search--(taken up by Ravi Vishwanadhula)
2] Book Page--(taken up by Piyush Jain)
3] Review Submission---(taken up by Yashwanth Kumar Datta.T)
==========================================================================================================================
### 1] SEARCH:
DESIGN:
Search: 
Up on successful login, user will be shown a search box to enter author/title/isbn number. 
Then results will be shown as per the search made. 


Implementation: 
Search:
Once the user has entered the keyword(author/title/isbn), then it will passed to app.route(/search) method where the search function will be there.
Will store the results from search function and then add href for every result. 
All the results will be shown as a list with href links. Upon clicking them specific book page will be opened. 


Testcases: 
If a user types a year, all the books with has that year should be shown, 
If a user types a string, all the books which has that sting in author/title should be shown. If there are none then “No search found with the given key word” message should be shown. 
If user hase’nt given any input then “Please enter author name or book title or isbn or year” message should be shown.

==========================================================================================================================
###2] BOOK PAGE:
DESIGN:
Search: 
Up on successful login, user will be shown a search box to enter author/title/isbn number. 
Then results will be shown as per the search made. 

Book Page:
Book selected from the search page will redirect to the book page, where the following details for the book are displayed:
●Title of the book
●Author Name
●ISBN Number
●Year of Publication
●Reviews

Implementation: 
Search:
Once the user has entered the keyword(author/title/isbn), then it will passed to app.route(/search) method where the search function will be there.
Will store the results from search function and then add href for every result. 
All the results will be shown as a list with href links. Upon clicking them specific book page will be opened. 

Book Page:
1.Retrieve ISBN Number from the url.
2.Pass the ISBN number to the book_page function and load the layout page withe the details of the book.
3.The book page is loaded which shows the details of the book.

Testcases: 
If a user types a year, all the books with has that year should be shown, 
If a user types a string, all the books which has that sting in author/title should be shown. If there are none then “No search found with the given key word” message should be shown. 
If user hase’nt given any input then “Please enter author name or book title or isbn or year” message should be shown.

====================================================================================================================
###3] REVIEW SUBMISSION:
DESIGN:
After the user searches for the selects the book link from the books page he will be directed to his review page where he will be provided with the details of the book along with 5 of top reviews and 3 of the mediocre reviews and 5 of low reviews. He would also have a section to write his own review on the book of he did not give any review for that book so far. 

Implementation:
Taking the name of the user and book selected I would create a database and store the name of the user, the selected book, and the review given along with rating. I would use the details in the database to display the other reviews on the book based on the rating. And store the given review in the database linking to his name and the book.

Test cases:
Considering the name of the person and the book selected I should display the previous reviews and collect his review and store his data. And again when he views the same book there should not be any place for him to review and his review should be displayed. 