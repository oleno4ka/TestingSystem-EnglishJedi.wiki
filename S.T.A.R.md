# S.T.A.R

## 1.Generating test-passing process dynamically in WPF. Pass my custom models to count right answers.
1. **Situation:**I want to organize test-passing process in the way,
 that allow user to give one answer a time, don`t give the abbility to return to
 previous answers and cheat.
2.  **Task:** Find information,how to generate WPF controls from code, 
how to make it correct from the point of score counting.
3. **Action:** I find how to generate grids in the internet.I decided to create class
 TestStardedPage  and generate all controls there. Also, i inherit custom classes,
 like TestCanvas,TestTabItem,NextButton and AnswerRadioButton from System.Windows,Controls 
to have the opportunity to pass my models into the generated grid.
4. **Result:** I have nice, usable program that enable to sum up user`s knowledge.


## 2.Trying to reduce code repeat
1. **Situation:** First, I wrote my program using SQLCommand and SqlConnection 
in the repository. As long as all of these commands have the same body, and are
 different only by parameters of command and stored procedure, I realize that I
should change it.
2.  **Task:** Rewrite repository in a way, that avoid code repeat.
3. **Action:** I wrote SqlCommandWrapper class with generics ExecuteReaders methods and GenericRepository.
4. **Result:** I reduce code repeat and code became more clear and understandable .


## 3.To sum up user`s knowledge by theme I need to change DataBase.
1. **Situation:** I need to check user`s knowledge by separate theme, there is 
no table in database to save such results.
2.  **Task:** Reorganize Question table and add QuestionTheme table. 
Separate and group questions by theme from list of tests.
3. **Action:**  I change my database, add QuestionTheme table. To group all
questions of tests by theme and count score to all Themes I used System.Linq.
4. **Result:** User can sum up his knowledge by all separate themes, not only by tests. 



## 4. Initialize whole list of tests in one time.
1. **Situation:**To initialize list of tests I must initialize list of questions ,
list of answers for each test, and list of marks for test, if user passed it.
2.  **Task:** Write method that get all necessary information from data table using
stored procedures.
3. **Action:** I wrote necessary stored procedures and method GetAllTestForUserWithMarks
that initialize whole list of tests in one time.
4. **Result:** After user is loged, he has infomation about all available tests, 
and information about his scores, if he passed some tests.


## 5. Create nice UI. Use Fonts.
1. **Situation:** I attached new fonts to my app. I need to add them in the way, they
will be saved in the App on other computers.
2.  **Task:** Find the way to save fonts.
3. **Action:** I serf the Internet resouses, find how to attach fonts in the XAML files.
I wrote style for each control that have new font.
4. **Result:** Application has nice User Interface and Fonts.