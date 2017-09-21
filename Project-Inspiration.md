Looking for open source quiz platforms already made that we can leverage large chunks of code from (to my knowledge, all of the below links have MIT Open Licenses meaning we can use from them as we please!):

I have highlighted the most promising resources. 

* **https://h5p.org/ - a new open source HTML5 plugin with a huge range of features specifically for flexible e-learning applications on both mobile and web. Seems very promising. Only issue is that it only currently integrates with Wordpress, Drupal, and Moodle. Apparently there is a possible work-around where one can have professors make the quizzes at a Wordpress site before integrating them into Sakai and exporting them elsewhere? Has a huge range of different interactive quiz options and even gamification.**

* _have a look here for an example of the huge range of content that they have https://h5p.org/content-types-and-applications._

* **https://surveyjs.io/ - a diamond in the rough. Open Source quiz builder library. Additional version called "Editor" with a friendly to use UI that has a Commercial License. https://github.com/surveyjs/surveyjs is the open source library for rendering the survey(they might also have analytics). https://www.surveyjs.io/Editor/Editor/#ae4f1607-46d1-45dd-b787-5d962ca05e56 is their very powerful Editor which can serve as inspiration but has the Commercial License. https://github.com/surveyjs/editor is the open source library for creating and editing surveys.**
    
    * **THIS THING EVEN INTEGRATES INTO YOUR OWN WEBSITE.**
   
    * This also looks really flexible because both the survey itself and the survey results are stored as JSON, which would make it pretty easy for us to extract info about how students answered the questions.

    * _Question - the Editor for SurveyJS is free to use but not for commercial reasons. As we are not using these quizzes to make any money and CIT is not a for profit business, can we still use this product??_ - Michael has told me in person that our use case is non-commercial and that we can definitely look into using the product. 
    
    * The library has an MIT Licence (https://github.com/surveyjs/surveyjs/blob/master/LICENSE) and a Creative Commons Non-Commercial License (https://creativecommons.org/licenses/by-nc/3.0/), which I'm pretty sure gives us a lot of flexibility to use and modify the software so long as we aren't using it commercially.

* **https://github.com/ThomasBurleson/angularjs-Quizzler This open source quiz app has a huge amount of potential for us to leverage, especially because it is written in Angular. Be sure to try out the app at: http://thomasburleson.github.io/angularjs-Quizzler/#/login putting in any random email address and password.**

* **https://github.com/UrbanInstitute/quick-quiz - another good quiz UI that uses jQuery. Does not have the same sort of progress tracking as the above. Provides a good backbone for how to input quiz data but this entry capability is also lacking. See demo at: http://urbaninstitute.github.io/quick-quiz/**

If we build a quiz creation side, better analytics, and integrate in a shibboleth login then this should already be a great MVP. 

* **https://github.com/LimeSurvey/LimeSurvey - open source massive quiz platform, seems to be a lot more powerful than what we need but maybe a good source of inspiration. Lots of different options. Here is their website https://www.limesurvey.org/ . Also uses JS.**

* https://github.com/motherjones/newsquiz - uses Google sheets to create the text for quizzes before converting this into JSON. I am certain that we could do the same for other Spreadsheet software like Excel to give Profs. this functionality option. http://www.motherjones.com/politics/2014/04/quiz-whos-more-metal-cats-or-their-owners/ (demo) Quiz itself doesn't look as pretty... 

* https://github.com/karanveerm/quizgen - this is a basic HTML quiz creator. Adding some pretty CSS elements to it so the creation of web elements is more intuitive would be an easy fix. Only thing it is in Python. 

* **https://github.com/grantnorwood/wp-pro-quiz - this is an even more fancy quiz creator which uses CSS and JS. A lot can be leveraged from this too.**

* https://github.com/tomwalker/django_quiz - a Django based quiz but still interesting to see and there might be ideas that can be leveraged from it too. Test website is http://www.revisemrcp.com/progress 

* https://github.com/zacharytamas/quiz-maker - uses Polymer(!) not sure how it looks though without downloading and running the code. 

    * also doesn't look like it has very many types of questions. All I see are multiple choice and open ended. Could be a good starting point though.

* http://robflaherty.github.io/quiz-generator/ - does not have an MIT license but I like the UX design and also really like the "preview quiz" feature so the Prof can see how their quiz will actually look before they send it out. 

Non-Open Source Inspiration: 

* https://www.typeform.com/ - I think they have the most beautiful surveys in the game. 

* https://docs.google.com/forms/ - has such good UI and UX. Making quizzes is so easy on this along with data analysis. If you go to settings you can also turn any of their forms into an actual quiz where a right answer assigns point values. 

* https://www.quiz-maker.com/- definitely _not_ open source but their UX gives good inspiration. 

Overall the quiz creation side seems to be more sparse than the quiz testing side which makes sense as it is a lot less exciting for open source developers who can easily make their own quizzes using familiar data entry. 

Resources to still look at:

https://elearninfo247.com/2010/09/14/free-quiz-and-test-maker-tools-plus-my-top-3/ - might have some good free and open source options. 