# Regex(Regular Expression) Practice :
-->Regular expressions are sequences of characters that define a search pattern, mainly used for string matching and manipulation.
Practicing regex involves activities such as:
Learning: Studying the syntax and rules of regular expressions. There are various online tutorials, courses, and books available for this purpose.

Testing: Experimenting with different regex patterns using online regex testers or built-in regex search features in text editors and IDEs. This

Problem-Solving: Solving regex-related problems on coding challenge websites, forms, or in educational resources. These problems often require applying regex to extract specific information from text or validate its format.

Creating: Developing your own regex patterns to solve real-world problems in data processing, text parsing, or form validation.

Refining: Refining your regex patterns to make them more efficient and accurate. This involves analyzing feedback, debugging, and optimizing your expressions.

### MatchCharacters and Purpose:
\w - [a-zA-Z0-9_] word characters

\s - whitespace characters

\d - [0-9] digit characters

\W - [^a-zA-Z0-9] non-word characters

\S - non-whitespace characters

\D - [^0-9] non-digit characters

. - any character

\n - newline characters

\t - tab characters

\r - carriage-return character

### Examples of Regex Practice:
1.Email:

=> [a-z]{3,50}(@)[a-z]{3,50}(.)[a-z]{2,3}

2.Password:

=> [a-zA-Z]{8,15}[@,-,_]

3.UserName:

=>[a-z0-9]{3,20}

4.Mobile No.: =>+\d{10,12}

5.Date Of Birth:

-Format:YYYY-MM-DD

=>\d{4}-\d{2}-\d{2}

6.Name:

=>[a-zA-Z]{3,20}

7.Gender:

=>[A-Za-z]{1,6}

8.ifscCode

-The first 4 characters represent the bank code.

-5th character is a 0 and is reserved for future use.

-The last 6 characters represent the branch code .

=>[A-Z]{4}0[A-Z0-9]{6}

9.Credit Card Number:

-only digits and is between 13 to 16 characters in length.

=>[0-9]{13,16}

10.Id:

-[A-Za-z]: Matches any uppercase or lowercase letter.

-\d+: Matches one or more occurrences of digit characters.

=> [A-Za-z]\d+