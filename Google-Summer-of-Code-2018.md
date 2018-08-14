#### Google Summer of Code 2018
---
<div align="right">
  <small><em>by <b>Rupav Jain</b></em></small>
</div>

#### Table of Contents
* [Candis Phase II](#candis-phase-ii)
* [Work Done](#work-done)
* [What I Learned](#what-i-learned)
* [Future Work](#future-work)
* [Credits](#credits)

#### Candis phase II
---
<p align="justify">
Following were the major goals to be achieved this summer:
</p>

- [ ] Include more DNA Microarray IO handlers than just AffyMetrix CEL files.
- [x] User authentication.
- [x] Database-driven application.
- [x] Download CEL files from NCBI using entrez utility.
- [ ] Documentation
- [x] Unit Testing - frontend
- [ ] Unit Testing - backend

#### Work Done
---
##### Community-Bonding Phase
> 24th April 2018 - 13th May 2018

<p align="justify">
In this phase, I got to know more about <a href="https://github.com/HelikarLab">candis</a> by the mentors in details. Mr.Achilles and Dr.Akram mentioned they wanted Candis production ready by the end of GSoC programme. I was required to implement user authentication, make Candis a database-driven application, and get it deployed on a platform for everyone to use. Candis already had a feature to convert microarray gene expression data in the form of CEL files into equivalent ARFF files. These ARFF files are used to work upon by the <a href="https://github.com/fracpete/python-weka-wrapper3">Weka platform</a>. This platform is being used for data analysis and predictive modelling. Mr.Achilles wanted me to implement a function to convert these ARFF files into pandas data frame which would then open an option to use python directly for the same Machine Learning tasks using scikit/keras/tensorflow. This was done in <a href="https://github.com/HelikarLab/candis/pull/98">PR #98</a>. Before merging anything in the codebase, I was required to integrate a continuous integration tool - 'travis' with candis. This would ensure that every commit is added to the codebase only after a successful travis build. We also needed testing tools to check if the app was working as expected. I chose PyTest for flask testing and Jest for ReactJs testing. Jest is the same tool used by Facebook (created the ReactJs library), so it already had a good support online. By the end of this phase I had set up my development environment and travis with test coverage tools successfully. I had also added a few test cases using Jest.
</p>

##### I-Phase: Adding Entrez
> 14th May 2018 - 13th June 2018

<p align="justify">
In this phase, I started implementing a feature which could download the CEL files from the <a>NCBI</a>. Mr.Achilles had already setup entrez module for the same purpose, I was required to enhance and complete this feature. I configured <a href="https://github.com/HelikarLab/candis/pull/61">get-candis script</a> which could install candis on a bare Linux/MacOS container/machine without any trouble. I added some basic UI features - delete stages from a pipeline, delete the whole pipeline, added defaults user settings etc. Refer <a href="https://github.com/HelikarLab/candis/pull/56">#56</a>, <a href="https://github.com/HelikarLab/candis/pull/51">#51</a> and <a href="https://github.com/HelikarLab/candis/pull/52">#52</a>. Completed the Entrez feature in this phase.
This was the layout/logic used in designing entrez utility in candis...
</p>
<div align="center">
  <img src="https://i.imgur.com/66LUabV.png" alt="candis-entrez-layout" width="100%"/>
</div>
<p align="justify">
And the UI part for this utility consists of 2 modal pages - A <a href="https://github.com/jaredpalmer/formik">formik</a> form to search data and <a href="https://github.com/adazzle/react-data-grid">ReactDataGrid</a> Data Grid for user to select and download one of the many CEL files available.
</p>
<em>See the entrez feature in action:</em>
<div align="center">
  <img src="https://i.imgur.com/m7PJAdO.gif" alt="candis-entrez-forms" width="100%"/>
</div>

<p align="justify">
In this period, there was a lot of discussion on database-driven application. We agreed upon using <a href="https://www.postgresql.org/">PostgreSQL</a> as the database and <a href="https://www.sqlalchemy.org/">sqlaclhemy</a> as an ORM.
</p>

##### II-Phase: Connecting Candis to database
> 14th June 2018 - 13th July 2018

<p align="justify">
In this phase, I implemented user authentication, adding database support, making the endpoints private. For user authentication, I used <a ref="https://pyjwt.readthedocs.io/en/latest/">JWT tokens</a> authentication, instead of session management. I created tables for storing user data, candis pipelines(a user creates) and the response of each endpoint(error or successful response). Advantage of having user authentication is that user can have private pipelines. For this, I had to implement one-to-many relationship between <code>users</code> and <code>pipeline</code> tables. Refer <a href="https://github.com/HelikarLab/candis/pull/121">PR #121</a> for more details. For making forms (without tears 😭) and data validation in ReactJS , I used <a href="https://github.com/jaredpalmer/formik">Formik</a> and <a href="https://github.com/jquense/yup">Yup</a> respectively.
</p>
<em>User authentication in action...</em>
<div align="center">
  <img src="https://i.imgur.com/F9ak4TN.gif" alt="candis-user-auth" width="100%"/>
</div>

##### Final-Phase: Finishing up - deploying!
> 14th July 2018 - 14th August 2018

<p align="justify">
In this phase, I tried deploying the application on <a href="https://www.digitalocean.com/products/droplets/">DigitalOcean droplet</a>. As per Mr.Achilles suggestions, I deployed the app with <a href="http://gunicorn.org/">gunicorn</a> as backend server, <a href="https://www.nginx.com/">nginx</a> as a reverse proxy backend server - redirecting requests from the client to the gunicorn application. For monitoring and controlling the processes, I used <a href="https://en.wikipedia.org/wiki/Systemd">systemd</a> script. The deployment was successful on a DigitalOcean droplet.
</p>

#### What I Learned
> How to tackle problems, and write quality code!
---
<p align="justify">
Know more about candis and my experience in the first phase of GSoC'18: <a href="https://rupavjain.wordpress.com/">Wordpress blog</a>. Get Started with testing: <a href="https://medium.com/@rupavjain/jest-react-and-preact-1ae20847ba92">Medium Story.</a>
</p>

#### Future Work
---
* Documentation and making test cases for backend still needs to be done.
* Currently, candis parses AffyMetrix CEL Files alone. More DNA Microarray IO handlers need to be implemented.
* We have a function to convert ARFF data into <a href="https://pandas.pydata.org/">pandas</a> <a href="https://pandas.pydata.org/pandas-docs/stable/generated/pandas.DataFrame.html">dataframe</a>. Weka is currently being used for data analysis and predictive modelling of DNA microarrays. But, now with pandas dataframe, we can implement the same using python Machine Learning libraries like <a href="http://scikit-learn.org/">scikit</a>. This way we can avoid using JVM, python-weka-wrapper and python-javabridge in candis.

#### Credits
---
<p align="justify">
It was a dream come true ✨ for me when I was given the opportunity to work for candis in Google Summer of Code 2018. I am extremely thankful to my mentors for giving me this opportunity. Mr. Achilles and Dr. Akram have been great mentors, guiding and supporting me through this remarkable journey. I am indebted to Mr. Achilles for sharing his knowledge and bringing me forth in the field of web-development. It was Mr. Achilles who introduced me to a very useful editor, vim. Mr. Achilles focusses on code quality, scalability of an application and using the different conventional principles (like the <a href="https://12factor.net/">12 factor app</a>, <a href="https://en.wikipedia.org/wiki/You_aren%27t_gonna_need_it">YAGNI</a>, <a href="https://en.wikipedia.org/wiki/KISS_principle">KISS</a>) while making a web application. This helped me to achieve writing quality code and structuring codebase as similar as possible to what was setup by Mr. Achilles in candis before I started working. The faith instilled in me by my mentors gave a boost to my confidence, and I was able to tackle and solve easy to hard issues in the project. Special thanks to Dr. Akram for giving invaluable inputs on improving the user interface of candis.
</p>
