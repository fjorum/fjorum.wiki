# Project Notes #

Right now fjorum is not much, just a few Java classes and Freemarker templates resembling vaguely the core of a forum application, cobbled together by one person - me. And I know very well that most projects never leave this first pre-alpha stage. 

However, there are some points in favor of fjorum:

* There is no other active open-source Java forum project with a serious "product"
* Without doubt there is a need for java-based forum software. PHP has become the synonym for "bad code quality" (not always justified, but often)
* People are fed up with features, the "back to simplicity" idea gets more and more traction
* I'm not a newbie, I write Java code for more than 15 years. 
* I did a fair amount of research, and think I decided on a solid mix of modern technologies
* The progress I made in a short time suggests that for a little team the task to write a real forum isn't as impossible as it seems
* I think I can find people in my network who have not the time to be a full-time team member, but help with specific problems, tasks and decisions
* Scott Adams (maker of Dilbert) wrote that the success of a project depends 50% on luck, and 50% on a good name. And I must say "fjorum" is an awesome name.

I will continue to work on "fjorum", and I won't quit when nobody joins, but it would be more fun in a little team. However, if you don't have the time, I'm also always open for suggestions and pull requests. 

If everything goes _really_ well, and "fjorum" reaches beta stage in good shape, I would try to get some funding for the project, so we can get at least some pizza, and maybe engage the next gear.

# Technical Notes #

Fjorum is based on the Ninja framework, which appears to be a lightweight alternative to Spring. This means we have the following technologies already included:

* Embedded Jetty Web-Server
* Hibernate
* Freemarker Templates
* Google Guice Injection and Transaction

There is no main class, Ninja is started via Maven (ninja:run or better jetty:run, allowing debugging in IDEs). 

The obvious candidates for a database were mySQL and PostgreSQL, and I decided to use the latter. I worked with both and PostgreSQL seems to have less issues while being closer to the SQL standard.

For the front-end, I'm still not sure which responsible layout framework to use. Right now there is Twitter Bootstrap used in the templates, but I must say that I'm not really happy with it. Maybe we should consider alternatives (like Foundation) before it is to late to make a change. 

# Project Guidelines #

* The project language is English, please don't use any other languages for issues, comments etc. (however, the GUI will be internationalized, having at least both a German and an English translation)
* Follow respected coding rules (DRY, KISS, SRP, YAGNI, LSP...)
* Use the GitHub issue tracker
* The code base is Java 8 and uses the new language features (e.g. Lambdas, Optional is preferred to null values, LocalDateTime is used instead of Data etc). Please try to follow this "new" style.
* Try to keep the code as simple and expressive as possible. Don't write long methods, don't nest if statements and for loops deeply. 
* Think twice before adding new dependencies to the project. Don't conjure heavy magick if it is not absolutely necessary.
* Indicate "lose ends" (in the code or the template) clearly with TODO
* Be careful when renaming stuff, there could be references not catched by the build process (e.g. in templates)
* Try to stay consistent, do things one way (e.g. use an Annotation, or do it in the code). If the "right" way isn't clear, take the time to discuss and to find a solution everyone can agree on. 