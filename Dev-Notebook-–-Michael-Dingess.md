## Bio

Michael Dingess is a 3rd year senior as UK, enrolled in both the undergraduate and graduate computer science programs at UK. Michael works currently on a research project for the CS department at UK on the topic of developing [Automated Optimization of Programs and Processing Tools in ASP](https://www.unomaha.edu/college-of-information-science-and-technology/natural-language-processing-and-knowledge-representation-lab/research-projects/optimization.php)

Michael is currently looking for a Summer 2019 Internship and would be happy to supply a resume :^)

## GCCR Word Count

2260 (This page only)

## Developer's Notes

_Dear Diary..._

### Client Meeting 1/29

After frantic deliberating between Tim (a team member) and Brian Cooper (the client spokesman) due to a mishap in email communication–Brian accidentally sending his reply to Tim's meeting time proposal email to himself only, instead of Tim and the team–we were able to setup a meeting date and time at Lexmark on 1/29 at 2:00pm. Brian was kind enough to sketch out a helpful map and directions for our exact arrival location. The team rendezvoused at Lexmark, with some of us carpooling. After waiting some time in a lobby, Brian came out and greeted us and took us to a meeting room where we met two other Lexmark employees staffed to our project. Their names elude me, but they had good technical insights into the project. 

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

### Scrum Meeting 2/22

During this meeting with Jeff, we discussed what we had done in the two weeks prior, what we hope to complete over the next two weeks, and any worries we had concerning the project so far. I had continued my work with machine learning for another project, which would be useful for our own project too. The team had gained access to our Microsoft Teams communication group with Lexmark. Initially only Tim was able to access the page, but we all gained access soon enough after making the issue known to Brian (the client). This group also features a files section with important information for us to work on our project. Most notable, the files section contained the training data we would use, along with whatever else we developed on our own. The section also contains a number of documents in the field of machine learning related to super-resolution of images which may prove useful to us.

### Team Meeting 3/2

The team met together in a room reserved by ourselves on the first floor of the Willy T. Library. Tim was sick and unable to make it, so the meeting consisted of myself, Siyuan, and Nolan. We first completed the Architecture assignment deliverable, portioning parts while taking input from the group as a whole. Then, using our depictions and information from the architecture assignment document, we developed slides for our architecture presentation which would be two days after (3/4). We were sure to leave a reasonable portion in both the architecture document and slides for Time to complete on his; for this we chose the Testing section, particularly because we were uncertain what to put there. Tim did a great job with it on his own. Lastly, we scheduled a meeting with Presentation U in the Study South for the following day (3/3). This is detailed below.

### Team Meeting 3/3

The team, trudging separately or in pairs through the snow and slush, met at the Study South for our appointment at 4:00 pm. Once fully gathered and after filling out the appropriate paperwork, we were sat down at a table in the corner by a Chelsea Page, one of the employees there. We ran through our presentation together, having previously only gone over who would speak when yet never having fully run through the presentation before (except Siyuan, who seemed to have some notes). The presentation seemed to go very well. Chelsea liked our pace and slides very much. She did advise us to be more concise, considering our overall time was 12 minutes, which is 2 minutes past our maximum allowed time and 5 minutes past our minimum. Afterwards we did revise the slides somewhat to make them more uniform, and we decided that I would give the conclusion rather than Tim in an effort to evenly distribute the amount of speaking given by each team member.

### Scrum Meeting 3/18

We met with Jeff as a team. Our previous work involved the architecture assignment, for which I had done the metrics, schedule, and pieces of the detailed design. Our plan next was to begin coding for the project.

### Team Meeting 3/20

We met for an hour in the 3rd floor of the science library as a group. We first did some research on existing OCR and super-resolution machine learning models, primarily to determine how existing models design their error metrics for the two models, particularly super-resolution (which still eludes me). Not much was found on the front of super-resolution, though it did become clear how an OCR error metric could be defined. We continued looking for models which we may be able to use for our project without extensive hacking. The most promising models were place in the "Links to Consider" page of the wiki.

### Team Meeting 3/22

We developed the basic outline for the project code. I threw together a command-line functionality for calling the project, specifying input, output, and model types. This much works swimmingly. We are now hoping to find an existing super-resolution (or OCR) model to then call from within this framework with the given input.

### Scrum Meeting 3/29

We met with Jeff as a team to discuss the progress of our project. He briefed us on the upcoming coding assignment and presentation. We told him what he had done the past week, setting up the framework and trying to find working models to plug into our project. He recommended that we find one soon or, if unable to find a  working model, to scratch the idea and instead start coding our own model.

### Scrum Meeting 4/3

We had another scrum meeting after the weekend. We hadn't met between the two scrum meetings, so there was little to discuss. We did have somewhat more information on the models we had been exploring which we were able to share with Jeff.

### Team Meeting 4/5

We met as a team to continue working on finding a functional model. Here, we were successful. We selected a model called neural-enhance, which is certified under the GNU Affero General Public License v3.0. (*See https://github.com/alexjc/neural-enhance file LICENSE for more detail.*) The license allows usage of the project for personal and commercial. The algorithm worked okay for the 'repair' functionality using their pretrained model, which performed no super-resolution but instead tried to improve the quality of the picture alone. This pretrained model was trained on celebrity facial images, so it didn't work too great on our pdf images, but it showed promise. We began making arrangements to train the model on our data.

### Scrum Meeting 4/10

I trained the model on my personal laptop, which took about three days in total. :(  I had attempted to get the algorithm working on both my desktop PC and my university virtual machine--neither were successful. It was not until after the model was trained and the project packaged together that I discovered a way to reliably replicate installation--the method being that the python 3.6 environment on my laptop, which was the key component to storing the dependencies, could not be replicated using the installation instructions; the reason for this still eludes me; fortunately, it is successful if you simply copy the environment folder, so it has now been included in the github repo. 

The model was trained on jpg images of the pdf, and was selected to provide 4x super-resolution. This also some performs some image enhancement. It seems work brilliantly well at super-resolution. When zoomed in, the parts are comparable in quality to the scanned and compressed image, but when zoomed out it looks much better. Oddly, the model introduces some red tinting to the pages; however, after grayscaling using an image editor, the output looks incredible! 

We reported our success to Jeff and our plans to implement the model within our own code. He advised us on logistical items such as including testing metrics in our coding assignment and organizing with the other Lexmark team for a final presentation date. Our worries were diminished at this point, now that we had a functioning super-resolution model.