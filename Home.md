* [System Diagram](https://github.com/SamArmand/Google-Expeditions-Reporter/wiki#system-diagram)
    * [Wedges](https://github.com/SamArmand/Google-Expeditions-Company-Challenge/wiki#wedges)
    * [User Stories](https://github.com/SamArmand/Google-Expeditions-Company-Challenge/wiki#user-stories)
        * [Converged User Story](https://github.com/SamArmand/Google-Expeditions-Company-Challenge/wiki#converged-user-story)
    * [Narrative](https://github.com/SamArmand/Google-Expeditions-Reporter/wiki#narrative)
* [Product Loop](https://github.com/SamArmand/Google-Expeditions-Reporter/wiki#product-loop)
* [Goals](https://github.com/SamArmand/Google-Expeditions-Reporter/wiki#goals)
* [Development Process](https://github.com/SamArmand/Google-Expeditions-Reporter/wiki#development-process)
* [Architecture Diagram](https://github.com/SamArmand/Google-Expeditions-Reporter/wiki#architecture-diagram)
* [Stakeholder Touchpoints](https://github.com/SamArmand/Google-Expeditions-Reporter/wiki#stakeholder-touchpoints)
* [Market Size](https://github.com/SamArmand/Google-Expeditions-Reporter/wiki#market-size)
* [Go-To-Market Strategy](https://github.com/SamArmand/Google-Expeditions-Reporter/wiki#market-size)
    * [Market Size](https://github.com/SamArmand/Google-Expeditions-Reporter/wiki#market-size-1)
    * [Actions to Take](https://github.com/SamArmand/Google-Expeditions-Reporter/wiki#actions-to-take)
    * [Early Adopters](https://github.com/SamArmand/Google-Expeditions-Reporter/wiki#early-adopters)
* [TUX Map](https://github.com/SamArmand/Google-Expeditions-Reporter/wiki#tux-map)
    * [5 Es](https://github.com/SamArmand/Google-Expeditions-Reporter/wiki#5-es)
        * [Enter](https://github.com/SamArmand/Google-Expeditions-Reporter/wiki#enter)
        * [Engage](https://github.com/SamArmand/Google-Expeditions-Reporter/wiki#engage)
        * [Extend](https://github.com/SamArmand/Google-Expeditions-Reporter/wiki#extend)
* [Narrative-Complete Product](https://github.com/SamArmand/Google-Expeditions-Reporter/wiki#narrative-complete-product)
    * [VR Application](https://github.com/SamArmand/Google-Expeditions-Reporter/wiki#vr-application)
    * [Firebase Cloud Module](https://github.com/SamArmand/Google-Expeditions-Reporter/wiki#firebase-cloud-module)
    * [Google Expeditions Reporter App](https://github.com/SamArmand/Google-Expeditions-Reporter/wiki#google-expeditions-reporter-app)
* [Punch List](https://github.com/SamArmand/Google-Expeditions-Reporter/wiki#punch-list)

# System Diagram

![](https://github.com/SamArmand/Google-Expeditions-Reporter/blob/master/Artifacts/SystemDiagram.png?raw=true)

## Wedges

* Allowing the teacher to view relevant information about a student's activity

* Obtaining relevant data from VR devices to display to the teacher

## User Stories

These are three user stories that are visible from the [system diagram](https://github.com/SamArmand/Google-Expeditions-Reporter/wiki#system-diagram).

1. The **teacher** _teaches_ the **students** the lesson in class.
2. **Students** _apply_ what they learned on the **VR devices**.
3. The **teacher** _monitors_ relevant information on **student** activity in the VR space.

After the last two [product sketches](https://github.com/SamArmand/Google-Expeditions-Company-Challenge/wiki/Product-Sketches), we can see that, while the third user story is the most relevant, we absolutely need to merge it with some aspect of the second user story in order to form a narrative complete product.

### Converged User Story

The **teacher** _monitors_ relevant information on **student** activity in the VR space that was collected while they were using the VR devices to _apply_ what they had learned in class.

## Narrative

A teacher teaches her students a class. She asks if they all understood. They automatically respond "yes". She asks if anyone has any questions. "No", they respond, almost robotically.

Without assessment, there is no way to know whether students have truly grasped the knowledge. VR allows for quick assessment of the learned skills in a virtual reality setting. A teacher can then monitor their activity to truly determine who grasped the knowledge, and who did not.

[top](https://github.com/SamArmand/Google-Expeditions-Reporter/wiki)

# Product Loop

![Product Loop](https://github.com/SamArmand/Google-Expeditions-Reporter/blob/master/Artifacts/ProductLoop.png)

[top](https://github.com/SamArmand/Google-Expeditions-Reportere/wiki)

# Goals

I’ve never worked on an EdTech (or VR) project before. This is a great opportunity for me to explore a completely new field in technology while simultaneously delivering a proof-of-concept which can eventually benefit both Google and the education sector.

I want to guide the team into delivering a product that is representative of their true potential - something that they will be proud to have created - not just a quick demo of something that already exists.

[top](https://github.com/SamArmand/Google-Expeditions-Reporter/wiki)

# Development Process

1. Design a UX Wireframe
2. Sketch the user flow
3. Mock up the interface
4. Gather Assets
5. Start coding
6. Implement **only** the designed interaction
7. **Stop** coding
8. Test
9. Validate the prototype with users
10. Rinse and repeat

[top](https://github.com/SamArmand/Google-Expeditions-Reporter/wiki)

# Architecture Diagram

![Architecture Diagram](https://github.com/SamArmand/Google-Expeditions-Reporter/blob/master/Artifacts/ArchitectureDiagram.png)

[top](https://github.com/SamArmand/Google-Expeditions-Reporter/wiki)

# Stakeholder Touchpoints

| Who                                                                            | How                                         | When                                |
|--------------------------------------------------------------------------------|---------------------------------------------|-------------------------------------|
| Project team <br/> (myself)                                                          | Talk to myself in the mirror                | Every morning at 7:30 AM            |
| Course administrators <br/> (Greg, Leland, J, Sonia)                                        | Email progress reports <br/> Presentations       | Weekly <br/> When required               |
| Subject matter experts <br/> (Cornell Tech students with knowledge of VR and EdTech) | Interview and have them try a new prototype | Whenever a new feature is developed |
| Teacher and students at a school                                               | Interview and have them try a new prototype | As needed throughout the semester   |

[top](https://github.com/SamArmand/Google-Expeditions-Reporter/wiki)

# Market Size

Global education expenditure is at about $5T annually. Only about 2% of education is digitized. The educational technology (EdTech) industry is expected to grow 17% annually to $252B by 2020.

Due to the current state of the Google Expeditions platform, we will focus on elementary, secondary, and combined schools in the USA, disregarding special-needs and vocational schools.

There are **97,369** public schools and **30,861** private schools (2012 est.) in the USA. Out of the public schools, **68.52%** are **elementary**, **24.94%** are **secondary**, and **6.54%** are **combined**.
We will assume that the same ratio applies to private schools.

**Source:** [US Department of Education](https://nces.ed.gov/programs/digest/d14/tables/dt14_105.50.asp) 

Average class sizes vary at about **26** students in elementary schools, **24** students in secondary schools, and **19** in combined schools.

**Source:** [US Department of Education](https://nces.ed.gov/surveys/sass/tables/sass1112_2013314_t1s_007.asp)

The Google Expeditions classroom kit is sold on Best Buy Education.

![BestBuy](https://github.com/SamArmand/Google-Expeditions-Reporter/blob/master/Artifacts/BestBuy_GEKits.png)

**Source:** [Best Buy](http://www.bestbuy.com/site/clp/googleexpeditions/pcmcat748302046351.c?id=pcmcat748302046351)

Due to the average classroom sizes, we assume that elementary and secondary schools will buy 30-student kits and combined schools will buy 20-student kits. We also assume that extra devices and Google Cardboard viewers are available for classes that vary in size.

Apart from equipment sales, Google has yet to monetize the Google Expeditions platform. Based on application prices in **App Store** (iOS) and **Google Play** (Android), other digital education platforms such as **[Amplify](https://www.amplify.com/)**, and premium content on **[TES](https://www.tes.com/us)**, we estimate schools to spend an average of **$100 per device per year**. This revenue is assumed to be received in-full by Google, as they will likely be the first to publish content, as they are currently doing with Google Expeditions.

![Market Size](https://github.com/SamArmand/Google-Expeditions-Reporter/blob/master/Artifacts/MarketSize.png)

The dollar value of the market size for this platform is about **$596,542,000**. If we estimate it within the Google Expeditions platform as a whole, then the platform's market size is estimated to be about **$2,642,349,562**.

[top](https://github.com/SamArmand/Google-Expeditions-Reporter/wiki)

# Go-to-Market Strategy

## Market Size

At first glance, the total market size seems rather small for this new feature, especially since Google would need close to 100% market penetration only to reach the $0.5B mark. If we factor in the sales of Google Expeditions classroom kits as well as additional devices and viewers, and then add to all that the possibility of Google monetizing the Expeditions platform through the sale of third-party content, this figure will rise dramatically.

This estimate of market size is very conservatively only considering US operations. Since Google Expeditions has extended its reach to the United Kingdom, and support for more languages is being added, Google Expeditions may sell quite well outside the US.

## Actions to Take

This product concept should not be viewed as a stand-alone product but rather as an extension of the Google Expeditions platform. As such, demonstrating the use of this reporting feature through another tour similar to the [Google Expeditions Pioneer Program](https://www.google.co.uk/edu/pioneer-program/), Google will be able to reach multiple institutions and get them to try out the system in the classroom. 

Google owns the most used search engine in the world, **[Google Search](https://www.google.com/)**, as well as the most successful advertising platform in the world, **[Google AdWords](https://adwords.google.com/)**, which will make it easier (and cheaper) to spread the word. Both these advertising platforms should be utilized.

The success of this product's entry to the market will depend on content availability and quality. Google can likely develop some content to start with, however it is important that third-party developers start developing good content in order to generate repeated business and a justify the value proposition. Google already has a network of [partners](https://www.google.com/edu/expeditions/partners/) developing the current content on Google Expeditions, however they should probably start distributing software development kits (SDKs) for Google Expeditions to unaffiliated software developers and content creators, possibly video game developers.

The salesforce partnership with Best Buy can continue in order to facilitate the sale of Google Expeditions Kits. Although, Google may want to consider vertically integrating distribution since this new feature can eventually be integrated into its already existing [Google for Education](https://www.google.com/edu/) campaign. 

## Early Adopters

It is rather difficult to acquire public schools as early adopters due to their management's limited control over curriculum and equipment budgets, therefore the bulk of marketing efforts will be placed on **private schools**, particularly those with a **strong STEM focus**.

Other possible early adopter groups are **homeschool** or **distance learning** students. Since this particular feature is being built to work with a cloud-based infrastructure, there is no need for the instructor and student to be on the same WiFi network or even anywhere near each other!

VR video game developers looking to expand into the EdTech space will be provided with the opportunity to do so.

[top](https://github.com/SamArmand/Google-Expeditions-Reporter/wiki)

# TUX Map

## 5 Es

![5 Es](https://github.com/SamArmand/Google-Expeditions-Reporter/blob/master/Artifacts/5Es-All.png)

### Enter

![5 Es Enter](https://github.com/SamArmand/Google-Expeditions-Reporter/blob/master/Artifacts/5Es-Enter.png)

### Engage

![5 Es Engage](https://github.com/SamArmand/Google-Expeditions-Reporter/blob/master/Artifacts/5Es-Engage.png)

### Extend

![5 Es Extend](https://github.com/SamArmand/Google-Expeditions-Reporter/blob/master/Artifacts/5Es-Extend.png)

[top](https://github.com/SamArmand/Google-Expeditions-Reporter/wiki)

# Narrative-Complete Product

## VR Application

The solution starts with any virtual reality (VR) educational technology application. In this use case, we focus on chemistry. After teaching a class on some topic, the teacher instructs students to complete a VR assignment.

![Chemistry VR](https://github.com/SamArmand/Google-Expeditions-Reporter/blob/master/Artifacts/ChemistryVR.gif)

In this case, a student is tasked with building the water molecule H<sub>2</sub>O. The student completes the task then submits the assignment. 

## Firebase Cloud Module

While the student is using the VR application, it is collecting various points of data such as: total time spent on an assignment, tasks completed out of the total list of tasks, steps taken, _et cetera_. This information is sent to a real time database built using Google's own Firebase cloud platform. 

![Firebase](https://github.com/SamArmand/Google-Expeditions-Reporter/blob/master/Artifacts/Firebase.gif)

Using this NoSQL database, information can be stored in any structure.

## Google Expeditions Reporter App

Information stored in Firebase is sent to the teacher's device running the main component of the solution: Google Expeditions Reporter.

![Google Expeditions Reporter](https://github.com/SamArmand/Google-Expeditions-Reporter/blob/master/Artifacts/GoogleExpeditionsReporterDemo.gif)

As soon as the student finishes the challenge and the information is relayed through the Firebase database and back to the Reporter application, the list of students who completed it is updated.

To view detailed information about the student's performance, the teacher clicks on the name and is then presented with various points of data and metrics.

[top](https://github.com/SamArmand/Google-Expeditions-Reporter/wiki)

# Punch List

![Punch List](https://github.com/SamArmand/Google-Expeditions-Reporter/blob/master/Artifacts/PunchList.png)