## Bio

Michael Dingess is a 3rd year senior as UK, enrolled in both the undergraduate and graduate computer science programs at UK. Michael works currently on a research project for the CS department at UK on the topic of developing [Automated Optimization of Programs and Processing Tools in ASP](https://www.unomaha.edu/college-of-information-science-and-technology/natural-language-processing-and-knowledge-representation-lab/research-projects/optimization.php)

Michael is currently looking for a Summer 2019 Internship and would be happy to supply a resume :^)

## GCCR Word Count

1070 (This page only)

## Developer's Notes

_Dear Diary..._

### Client Meeting 1/29

After frantic deliberating between Tim (a team member) and Brian Cooper (the client spokesman) due to a mishap in email communication–Brian accidentally sending his reply to Jim's meeting time proposal email to himself only, instead of Tim and the team–we were able to setup a meeting date and time at Lexmark on 1/29 at 2:00pm. Brian was kind enough to sketch out a helpful map and directions for our exact arrival location. The team rendezvoused at Lexmark, with some of us carpooling. After waiting some time in a lobby, Brian came out and greeted us and took us to a meeting room where we met two other Lexmark employees staffed to our project. Their names elude me, but they had good technical insights into the project. 

Brian gave us an overview of the project. We had a Q&A type discussion, asking and telling questions and information as they came to our mind. The first thing we learned was that two teams had worked on the project last year. Neither teams got very far on the project: one team created a gui and some other dev tools, while the other team focused more on the machine learning aspect of the project, but neither project attained impressive results. Both projects are said to be hosted on GitHub, one being private and the other being public. We are looking to obtain URLs and access to these repositories, as well as to contact these teams for suggestions/recommendations on paths. We asked what pitfalls the teams had run into. One team said they needed to be made to meet more often. The other team said that they need more proportional division of labor, since the machine learning side of things (the bulk of the project) had fallen to one team member. 

We did glean some useful information from speaking about the previous attempts. It is very slow and cumbersome to process an entire page image at once, and it may be far better to take just sections of the image at a time. We also learned that the client is most interested in having the tool itself, and not how they interact with the tool. In fact, they said it would be perfectly good to simply run the tool in the command line and provide the inputs that way, and as long as the tool can be setup via a makefile or a similar executable, they will be satisfied. They are most interested in the applicability and accuracy of the image decompression.

Beyond this, we learned a number of other facts
1. We will not be working with color scans.
2. The goal is to use OCR (word recognition) to obtain just the text from the inputted scanned image. Because of this, it would be most effective to use the OCR text output as our performance metric, comparing the text with the OCR of the original image. This approach may be difficult and slow, but it would be most optimal. 
3. Training data (and inputted images) will be office documents that are first printed, scanned, and compressed. The compressed versions are what we are given as training data and inputs.
4. We may be limited on training data. 
5. The client prefers concise documentation, and meetings with the group only as necessary. 

As for how future meetings will take place, we will be given information for a Microsoft software named 'Teams' which we will use to communicate with Lexmark. Additionally, we will be provided OneDrive access to the training data as well as a number of pertinent research papers which may be useful.

The meeting lasted an hour, as another Lexmark group had the room reserved. They did not interrupt us though, as we were just finishing up as they came to enter.

### Dev Notebook 1/30 (In place of Scrum Meeting – Snow Day)

Last week we met with our client and elicited useful information and requirements for the project. 

The limitations I foresee is the ability for pipelining the OCR software with our algorithm, development of an evaluation metric using the OCR software, the speed of these tools, and the amount of training data we are given.

My plan for next week is to compile the project requirements with my team, obtain access the previous teams' github repositories and possibly establish contact with one or two of the old teams' members, familiarize myself with the Microsoft 'Teams' software, and peruse the pertitent research documents recommended by the Lexmark team. The latter goals are dependent on Brian having the time and get-go to setup and send us access to the mentioned information.

### Scrum Meeting 2/16

Jeff asked questions such as what we had worked on previously, what we plan to work on, and what possible pitfalls we expect we might encounter. We had met with our client and to get and introduction and gather requirements. We were largely stalled in our project until Brian (the client) provided us with access to the necessary documents (previous github repos, training data, technical papers). But we were still able to review general machine learning techniques during that time.

### Team Meeting 2/18

The meeting lasted slightly more than hour. We met in the second (technically the third) floor of the Science Library on campus. The bit item on the agenda was developing and completing the Project Plan assignment. Tim worked on, wrote, and completed document 1 during the meeting with input from the team. I developed document 3 with input from the team. Siyuan setup the Requirements document during the meeting and filed in some of the content. Nolan had arrived late and left early, because he had forgotten we had a meeting planned and needed to leave early for class; however, he more than made up for this by filling in the vast majority of the Requirements document himself. I've very happy with my team this semester.