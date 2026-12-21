# Web Development Labs in HTML, CSS, JavaScript and PHP

These independent exercises cover DOM events and a server-side MySQLi insert. The browser pages run locally. The PHP example assumes its own database schema.


## Exercise index

| Project | Description | Concepts demonstrated | Status |
|---|---|---|---|
| [Multiplication exercise](JavaScript/javascript-dom-exercises/test%232.html) | Submit an answer and inspect feedback. | Events and conditional logic | Correct, incorrect, blank and nonnumeric cases checked |
| [DOM replacement](JavaScript/javascript-dom-exercises/test%233.html) | Replace a heading with a paragraph. | DOM creation and replacement | Browser interaction checked |
| [Dice exercise](JavaScript/javascript-dom-exercises/dice-roller/test%20for%20random%20img%20.html) | Roll two dice and update images and a counter. | Random values and DOM state | Four rolls checked across all six face images |
| [MySQLi insert example](PHP/assignment.txt) | Read a PHP snippet that inserts one employee row. | Connection setup and persistence | Insert and repeated execution checked |

The separate local Arts and Crafts page was completed through Codecademy's web development curriculum. Codecademy supplied the exercise specification and visual resources.

## Try the browser exercises

Open any linked HTML or JavaScript exercise directly in a browser with its adjacent images and stylesheets. These examples require no web server. The PHP assignment runs in a terminal and needs PHP CLI with MySQLi and a running disposable MySQL database. In the multiplication exercise, try a correct answer and an incorrect one. On the dice page, roll once and observe the two images and counter.

## PHP and limitations

Verify `php -v` and check that `php -m` lists `mysqli`. Start the database, then execute this SQL as the local schema owner:

```sql
CREATE DATABASE example_lab;
USE example_lab;
CREATE TABLE employe (id INT PRIMARY KEY, name VARCHAR(50) NOT NULL);
```

Create a dedicated local example_writer account using a private password and grant only INSERT on example_lab.employe. Supply the following environment variables in the calling process. Supply the password privately through your shell or secret store.

| Variable | Example |
|---|---|
| LAB_DB_HOST | 127.0.0.1 |
| LAB_DB_PORT | 3306 or your disposable service's port |
| LAB_DB_NAME | example_lab |
| LAB_DB_USER | example_writer |
| LAB_DB_PASSWORD | Private value supplied at runtime |

Run PHP with the assignment file as its argument, for example `php PHP/assignment.txt` from the repository root. The first run inserts fictional row 100. Repeating the example preserves the existing row and prints an informational message. Connection errors produce a generic failure. The .txt file is intended for the PHP CLI.


## Browser examples

![Multiplication page displaying feedback for a submitted answer](docs/previews/multiplication.png)

![Dice exercise showing two local face images after a roll](docs/previews/dice.png)

In offline Chrome, the quiz rejected blank answers even for a zero product, the DOM example inserted a neutral paragraph, and the dice counter and all six face images were verified. A nonwinning roll cleared the previous win message.

## Author

Maa'n Harahsheh.

## License

The [MIT License](LICENSE) covers the author's scripts in `JavaScript/javascript-dom-exercises/test#2.html`, `test#3.html` and `dice-roller/test for random img .html`, and the PHP implementation in `PHP/assignment.txt`. The grant applies to original code authored by Maa'n Harahsheh. Third-party libraries, images, artwork, audio and other externally supplied materials retain their own terms.
