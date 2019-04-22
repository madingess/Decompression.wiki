**DEV NOTEBOOK FOR NOLAN CHANCELLOR**  
This developer notebook will contain progress made towards the project, any meetings had with the customer, any meetings had with the scrum master, and other ideas related to the project. The purpose of this notebook is to chronicle the process of creating the application for the client and to use as a resource for important information about the project.

The project involves creating an application that uses machine learning algorithms to enhance the quality of text in compressed images. While the project was original intended for the use of optical character recognition, we as a team decided that it would be far too much work to try to get both an algorithm for OCR as well as super resolution. Since we were able to find some prepackaged, open-source software for super resolution, we decided build our project around that and retrain it for our purposes. This led to a quite highly functional machine learning model that would almost certainly be better than anything we built ourselves. This also alleviated quite a bit of time and effort from writing the code for the project, but it is unlikely that much time was saved in total due to the amount of extra time we spent researching for the models.  

We as a team chose to do this project because we all showed interest in machine learning, that this project seemed somewhat difficult but not too difficult, and that we could supposedly all be able to work on it with our differing environments, however we would come to find out that this would not be the case as we had extreme difficulties installing required dependencies on anything other than Linux. In theory, these dependencies could be installed on both OSX and Windows, but installing on these machines was significantly more difficult I believe due to the dependencies being built for Linux originally and other OS's being an afterthought. We had some success getting a Windows version working, but it was far too inconsistent to consider the project as working on Windows.

Date: 1/29/2019  
&nbsp; &nbsp; First meeting with customer, Brian Cooper. He explained the general requirements of the application, explained that he intended to primarily use Microsoft Teams to communicate and exchange documents, explained how the previous semester's team performed on the project, neither of which were able to complete the task, asked us if we wanted the last semester's code to either use or reference in our application, to which we said yes, and gave some ideas as to how we could maximize our small amount of training data to give our algorithm the best chance of working properly. An important note that he gave to us was that while it was much preferred to complete both models for the project, it would be better to focus on completing at least one of them, that if completing both would be too much work, then completing only one would be acceptable, and finally, that it may be easier to complete the super resolution model considering not only that we could personally evaluate the images for success, but there would be no extra implementation for something like OCR.

Date: 1/30/2019  
&nbsp; &nbsp; Meeting with scrum master cancelled due to school closing for cold weather.

Date: 1/31/2019  
&nbsp; &nbsp; Started studying machine learning online with the hopes of being finished before spring break.  

Date: 2/6/2019  
&nbsp; &nbsp; First meeting with scrum master. Most of us explained that we had been studying machine learning and plan to continue doing so. My biggest concern was the lack of customer communication.

Date: 2/13/2019  
&nbsp; &nbsp; Microsoft Teams set up for communicating with customer and exchanging files.

Date: 2/18/2019  
&nbsp; &nbsp; Team meeting. Began working on requirements specifications. Distributed parts of the assignment to members of the team for them to complete.

Date: 2/21/2019  
&nbsp; &nbsp; Completed requirements specifications.

Date: 2/22/2019  
&nbsp; &nbsp; Scrum Meeting with Jeff. We discussed our progress in the past week and our plans for the next. Most of the progress and plans from each member were about learning machine learning. We also discussed that we spent some time completing the requirements specifications. We got set up with a Microsoft Teams group from Brian, which contained many of the files given to us from our initial meeting, as well as the training data for the project. My biggest concern at this point in time is simply completing my studying of machine learning.

Date: 3/2/2019  
&nbsp; &nbsp; Team meeting. We completed the architecture assignment and created a presentation that we would present to class the following week. The meeting was held for over an hour, enough to to ensure the architecture document was completed, after which we left to complete the presentation on our own time.

Date: 3/3/2019  
&nbsp; &nbsp; Team meeting. We met at PresentationU to prepare ourselves for and as a requirement of our architecture assignment presentation the following day. The feedback we were given was mostly positive, leaving us feeling confident about the presentation.

Date: 3/4/2019  
&nbsp; &nbsp; Architecture assignment presentation. We presented the architecture of our project that we had finished on 3/2 to the class.

Date: 3/11/2019 - 3/15/2019  
&nbsp; &nbsp; Spring break. Much of the work on the project was finishing learning about machine learning. By the end of the week, I felt comfortable enough in machine learning for the project.

Date: 3/18/2019  
&nbsp; &nbsp; Scrum meeting. We explained that we had finished working on the architecture assignment and presentation as well as presented it, and that we planned to begin researching our options for open-source, prepackaged machine learning models that we could use for our project, as well as implement the basic structure of our project, which included accepting an image as a command line argument.

Date: 3/20/2019  
&nbsp; &nbsp; Team Meeting. We began researching OCR and super-resolution models online in the hopes of finding an open-source program that we could use as a starting point. We discussed how we should prioritize one model to ensure that something was working before the deadline and we believed the OCR model to be a better priority, due to the obvious way we could use it as an error metric when training our data.  
&nbsp; &nbsp; Later, we had finished the basic framework for our project, what remained was finding a good prepackaged machine learning model, retraining it, and putting a call to it in our program.

Date: 3/29/2019  
&nbsp; &nbsp; Scrum meeting. Jeff reminded us of the upcoming coding assignment and presentation. We explained that we had finished setting up the framework for our project as well began searching for any promising machine learning models that we could use in our project. We had hoped to had settled on a specific model to use within the next week so we could begin retraining it for our purposes.

Date: 4/3/2019  
&nbsp; &nbsp; Scrum meeting. Since we hadn't met since the last scrum meeting, we had little to discuss. We had not done much to progress the project over the weekend and much of our responses were similar to the last scrum meeting.

Date: 4/5/2019  
&nbsp; &nbsp; Team meeting. We spent this time concluding much of our research and ultimately decided on a single model that we would try to work on retraining individually.

Date: 4/10/2019  
&nbsp; &nbsp; We finished retraining the model and found it to have quite good, but not amazing results. We took some time to perform unit and acceptance testing on the retrained model and while we were able to increase the quality of images we gave to it, but we were unable to completely remove jpeg artifacts. Due to the coding assignment deadline coming in two days, we determined that our best option was to use the retrained model as it is so we could implement it in our project quickly and complete the necessary coding assignment documents.  
&nbsp; &nbsp; Scrum meeting. We explained that we had spent the last week retraining the model we chose and had just finished it. We planned to implement the model in our code to complete the basic part of our project and write the coding assignment document and presentation. This would be our final scrum meeting with Jeff.  
&nbsp; &nbsp; Later, we completed the implementation of the open-source model into our project and performed integration, acceptance, and system testing.

Date: 4/11/2019  
&nbsp; &nbsp; We began the coding assignment document and presentation and completed the coding assignment document.

Date: 4/14/2019  
&nbsp; &nbsp; We completed the coding assignment presentation powerpoint.

Date: 4/16/2019  
&nbsp; &nbsp; We met at PresentationU to practice our presentation for the class for the coding assignment. We were given some useful advice that included the removal of a somewhat redundant slide as well as adding more content to a couple slides so they didn't appear as empty. Otherwise, our reviewer said we gave the presentation very well.

Date: 4/17/2019  
&nbsp; &nbsp; We gave our coding assignment presentation to the class. This is not the presentation we would give for our customer.

Date: 4/23/2019  
&nbsp; &nbsp; We will have our final meeting with our customer to explain the results of the project as well as discuss how our presentation to him may go.

Date: 4/24/2019  
&nbsp; &nbsp; We will give our final presentation for the entire project to our customer and the class.

Date: 4/26/2019
&nbsp; &nbsp; Our project will be officially considered complete, regardless of the state of its actual completion.


Developer Notes Word Count: 1650  
GCCR Word Count from mid term grade: 2711  
Coding Assignment Doc: 277  
Total GCCR Word Count: 4244