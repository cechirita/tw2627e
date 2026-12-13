# Lab 10 - ajax

*Use the lecture notes to revisit the main concepts related to XML, JSON, and AJAX from [lecture 10](https://cs.unibuc.ro/~cechirita/twe/c10), and solve the following exercises.*  

## XML, mon amour

1. Write an XML file `cinemateca.xml` that contains details about two films of your choice. The file should contain at least the following details on each film: title (and the language in which the title is recorded), genre, director, year of production,
writer, producer, actors (1-2, if there exist, and the type of role they have: leading, supporting), score.  
[Validate](https://www.w3schools.com/xml/xml_validator.asp) the syntax of the XML file and correct any possible mistakes.

2. Create two files, `cinemateca.html` and `cinemateca.js`. Convert the content of the file `cinemateca.xml` to a JavaScript object using `DOMParser`. Display in the HTML file, using unordered lists, the content of the JavaScript object newly created.

## JSON

3. Convert the content of the file `cinemateca.xml` in JSON format and save it in a file `cinemateca.json`.  
Validate the file using [https://jsonlint.com/](https://jsonlint.com/) and correct any possible mistakes.

## http server up!

4. Do you still remember [how the internet works](https://developer.mozilla.org/en-US/docs/Learn/Common_questions/Web_mechanics/How_does_the_Internet_work)? Really? Really really? How about a [web server](https://developer.mozilla.org/en-US/docs/Learn/Common_questions/Web_mechanics/What_is_a_web_server)?  
Let's start a server then! Follow the instructions from [here](https://developer.mozilla.org/en-US/docs/Learn/Common_questions/Tools_and_setup/set_up_a_local_testing_server) to start an http server using Python.  
You will use this server to solve the exercises below.

## AJAX

Download the file `fonoteca.zip` from the `resources` directory. Your main task is to modify the HTML and JavaScript file to create a web collection of music records.  

The web page will be split in two: on the left side, we will have an image gallery with the covers of the music records. On the right side, we will display the details of a record when clicking the image of its cover.

5. Add JavaScript code to the file `fonoteca.js` to obtain, using [`fetch()`](https://developer.mozilla.org/en-US/docs/Web/API/fetch), the list of albums from the file `albums.json`.  
*Hint: don't forget to access the page `fonoteca.html` using the web server you opened at the previous exercise: http://localhost:8000/fonoteca.html*

Add to the div `#gallery` the images of the album covers and their names. *Hint: Use `display:grid`.*

6. When clicking on an image, launch a new `fetch()` to obtain the file with more details on the selected album. The files are named according to the position of the album in the JSON Array. Display the content of the file in the div `#info` (add appropriate HTML elements, don't display the content simply as an unstructured text). 

## extra
7. Add to the `fonoteca.html` page a search field to filter the list of albums displayed in the image gallery: you should display only the albums that have the word filled in the search input as a substring in their title, artist name, or release year.  

8. Add HTML and CSS code to create a complete web page.




