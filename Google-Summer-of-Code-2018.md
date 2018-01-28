# About SUMSarizer
SUMSarizer makes it easier to measure cookstove adoption. About 40% of the global population relies on burning traditional fires to cook their food. The inhaled smoke from these fires will kill about 3 million people in 2018 -- more than AIDS, malaria, and tuberculosis combined. That makes traditional cooking one of today's greatest public health crises. Improved cookstoves, which burn traditional fuels like wood and charcoal but reduce smoke emissions, have been promoted by many governments and organizations as a tool to help alleviate this crisis.

The governments and organizations that promote these cookstoves want to make sure that improved cookstoves are highly adopted. To measure adoption, researchers deploy stove use monitoring systems (SUMS), which are sensors that record long-term data about the temperature of the cookstoves. The data from these sensors is time-series of temperatures and timestamps that can span weeks or years. 

Stakeholders want to reduce the millions or billions of temperature readings into individual cooking events. Spikes in temperature relate to cooking, but often in complex ways. Many papers have been published trying to define explicit algorithmic definitions of cooking, but there are always caveats, so these explicit algorithms almost always fall short of accurately defining cooking events. Take, for example, the chart below which shows cooking (red) and not cooking (black). Defining an explicit algorithm to reliably predict cooking events across a wide variety of stove designs and cooking techniques is very difficult. For example, in some cultural circumstances, a monotonic reduction in temperature over the 30-minute period signifies that the stove is not longer being used, but the same data in another culture may actually represent a cooking mode (e.g. very low-power simmering).

SUMSarizer is a tool to simplify analyzing SUMS data from raw temperatures into cooking events. SUMSarizer comprises a GUI and Super Learner-powered analysis to enable coding naive users to apply supervised ensemble machine learning to the cookstove event detection problem. User "brush" a small subset of the time series data to label what they believe to be cooking, then SUMSarizer uses those labels as a training set to label the remainder of the dataset. This system is useful for generating powerful context-specific models for identifying cooking events across a variety of cultural and sensor idiosyncrasies. 

Tell the students a bit about your organization. Here’s some questions you might want to answer:

What software are you creating?
Why is it interesting?
Who uses it?
What languages is it written in?
How is it going to change the world?
Contacting MySubOrg
IRC/Chat system URL/directions/coordinates
Mailing list and/or forum info
Be sure to list contact methods you actually use and will have mentors monitoring!

Include any special instructions/info about communicating, e.g.:

What time zones are your mentors in?
Do you prefer it if GSoC students introduce themselves first (where?) or just dive in?
Are there any common mistakes students make when making a first impression?
Getting Started as an Applicant
Links to setup instructions, generally for “new developers”, goes here. Some suggested things to answer:

Where is the link to a setup guide for new developers?
Are there any unusual libraries/applications that need to be installed first?
What type of source control do you use? (include links to help and setup guides!)
What’s the process for submitting your first bug fix?
Where should students look to find easy bugs to try out?
Writing your GSoC application
Links to (and advice about) applications and the application template goes here. Remind your students that your sub-org name must be in the title of their applications! As a sub org, all students will submit an application to the umbrella org.

Here’s a link to the master Summer of Code Student Template for DIAL Open Source Center.
20xx Project Ideas
NOTE: You should usually have at least a couple of project ideas, ranging in difficulty from beginner to expert. Please do try to have at least one, preferably several beginner tasks: GSoC gets a lot of students with minimal open source experience who feel very discouraged (and sometimes even complain to Google) if orgs don’t any have projects at their level.

1. Project “Name”
Project description: Make sure you have a high-level description that any student can understand, as well as deeper details.
Skills: programming languages? specific domain knowledge?
Difficulty level: Easy/Intermediate/Hard classification. Students ask for this info frequently to help them narrow down their choices. Difficulty levels are something Google wants to see, so these aren’t optional; make your best guess.
Related Readings/Links: Was there a mailing list discussion about this topic? Other documentation? Standards you want the students to read first? Bug reports or feature requests?
Potential mentors: A list of mentors likely to be involved with this project, so students know who to look for on chat/discussion venues if they have questions. If you’ve had trouble with students overwhelming specific mentors, feel free to re-iterate here if students should contact the mailing list to reach all mentors.
2. Project “Name”
Same pattern as the previous project, etc. Unless there’s a compelling reason to sort in some other order, ideas should be ordered approximately from easiest to hardest.

