# Lab 9 - forms

*Use the lecture notes to revisit the main concepts used in creating forms from [lecture 9](https://cs.unibuc.ro/~cechirita/twe/c9) and solve the following exercises.*  

## it's regex time!

Read the [tutorial](https://regexlearn.com/learn/regex101) on defining [regular expressions in JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions). The tutorial will be useful for solving the next exercises: you will need to define patterns for validating the content of form widgets. You don't have to finish the entire tutorial now, but it might be useful to start it; you can come back to it when you'll need to define more complex expressions.

## [space is the place!](https://www.youtube.com/watch?v=7iAQCPmpSUI)

Download the files `form.html`, `style.css` and `form.js` from the directory `resources`. Your main task is to change the HTML and JavaScript files to create a form for requesting the entrance to the Solar System for extraterrestrial beings. Use the image `screenshot.png` from the directory `resources` as a guide for creating the form. 

1. Add relevant attributes to the `form` HTML element: the form should use the `post` method for communicating with the server, its URL should be 'Earth', and the response should be loaded in the current browser window.

## [multipass](https://www.youtube.com/watch?v=NVPLqbWXdDA)

2. Add to the form a section corresponding to the extraterrestrial visitor's personal information.  
Add a field for: 
- their name (the minimal length of the filled-in text should be 3 characters, while the maximal one should be 30; this should be a mandatory field), 
- the unique intergalactic ID  (minimal length 8, maximal length 20; add a pattern validation of your choice; mandatory field), 
- the date of birth (most recent date 9th of December 2026, oldest 1st of January 1800; mandatory field), 
- the gained social credit (interval between 0 and 2000 credit points; the step should be of 50 credits; don't forget to add a label with the selected value; mandatory field), 
- a photograph (any image file extension should be accepted), and
- the race. The race can be one of the following: [Autobot](https://en.wikipedia.org/wiki/Autobot), [Daimons](https://en.wikipedia.org/wiki/Death_Busters#Daimons), [Deep Ones](https://en.wikipedia.org/wiki/Deep_One), [Experiment](https://en.wikipedia.org/wiki/List_of_Lilo_%26_Stitch_characters#Experiments), [Goa'uld](https://en.wikipedia.org/wiki/Mythology_of_Stargate#Goa'uld), [Hutt](https://en.wikipedia.org/wiki/Hutt_(Star_Wars)), [Jawa](https://en.wikipedia.org/wiki/List_of_Star_Wars_species_(F%E2%80%93J)#Jawa), [Kryptonian](https://en.wikipedia.org/wiki/Krypton_(comics)), [Mandalorians](https://en.wikipedia.org/wiki/Mandalorians), [Martian](https://en.wikipedia.org/wiki/Mars_in_fiction#Life_on_Mars), [Protoss](https://en.wikipedia.org/wiki/StarCraft#Story), [Rodian](https://en.wikipedia.org/wiki/List_of_Star_Wars_species_(P%E2%80%93T)#Rodian), [Romulan](https://en.wikipedia.org/wiki/Romulan), [Tleilaxu](https://en.wikipedia.org/wiki/Bene_Tleilax), [Vogon](https://en.wikipedia.org/wiki/Vogon), [Wookie](https://en.wikipedia.org/wiki/Wookiee), [Xenu](https://en.wikipedia.org/wiki/Xenu), [Yeti](https://en.wikipedia.org/wiki/Yeti_(Doctor_Who)), [Zerg](https://en.wikipedia.org/wiki/StarCraft#Story).  
*GEEK-OH!-METER: How many of the extraterrestrial lifeforms above do you recognize?*

The list of options for the field corresponding to the race is quite long (20 options). What sort of HTML element is the most appropriate for this task? Can you think of a better way of structuring the data? Suggest an alternative way of presenting the available race options.

3. Add to the form a section corresponding to the contact information of our guest. We're interested in:
- the galaxy from which they come (mandatory field)
- their home planet (mandatory field)
- their full address (the *textarea* field shouldn't be resizable; mandatory field)
- their phone number (mandatory field; use a pattern for validating the intergalactic format of your choice)
- their email address (mandatory field)
- the URL of their personal web page (mandatory field; use a pattern of your choice)

*Which of these fields could be redundant in the context of intergalactic speculative visits?*

## [we're all different](https://www.youtube.com/watch?v=nSRwzP23ifI)

4. Add to the form a section for the physical appearance of the visitors. Add fields for their:

- height (values between 10 and 300 cm; mandatory field)
- weight (values between 1 and 500 kg; mandatory field)
- number of limbs (mandatory field)
- number of eyes (mandatory field)
- color (hint: use the HTML element for selecting the color. The color should be remembered from one page visit to the next; use `localStorage`. In addition, when choosing a color for the guest, the background color of the page will be changed accordingly).

## [just visiting](https://www.youtube.com/watch?v=KWMSpxTrfbo)

5. Add to the form a section for registering details of their visit:
- date of arrival (interval of 10 years starting with the 9th of December 2026; mandatory field)
- estimated time of arrival (mandatory field)
- type of stay (temporary or permanent; the value `temporary` should be preselected; mandatory field)
- purpose of the visit (several options should be available; the value `invasion` should be preselected; mandatory field)
- other details pertaining to the visit.

## [the button](https://www.youtube.com/watch?v=Y0ZuNg17ZdU)

6. Add a button for sending the form. When pressing the button, the additional validation of the fields will be called (the validations implemented in JavaScript). If all fields are validated, replace the form with a message announcing the data submission. Go wild! (add an image or animation etc.)

## [postform](https://en.wikipedia.org/wiki/The_End_of_Everything_(Harrison_novel)) 

7. Change the CSS style of the form. Align the elements, space them (pun intended) more effectively etc. 

8. Review the [list of criteria](https://alistapart.com/article/sensibleforms/) to follow when creating forms. How well structured is the form? Have you always used the most appropriate HTML elements? How would you divide the form differently so that we don't end up with a very long list of fields to be filled in on a single page?





