# Week 3 Blog 
## Book APIs
This week, I focused on finding an API for the book recommendation portion of the app. I found the [Google Books API](https://developers.google.com/books/docs/v1/getting_started), which seems to be a good option. I need to play around with it more and do more research. I can search by author, title, and subject, which would be useful for recommendations. To search by subject, I used the BISAC subject code list [BISG Code List](https://www.bisg.org/complete-bisac-subject-headings-list). A constraint is that I don't think I have access to all codes for free. It might also be tough to include codes for all possible subjects/genres. However, I could pick some generalized subject codes, and include that in the Book Club App. I used postman to test the connection with the Google Books API, and the connection was established successfully. One possible constraint is that I'm only able to create 12 projects through google (I already used one for a test to get the API key). I'm not sure if this will become a problem or if I only need 1 project for the whole app.

Included an example searching for the Dystopian BISG Subject Code: 
<img width="1276" alt="Screenshot 2024-09-16 at 3 23 47 AM" src="https://github.com/user-attachments/assets/ac39aa2b-56e3-4313-a9f4-b9fd4e8f1b06">

References: https://stackoverflow.com/questions/48660015/how-to-get-list-of-categories-in-google-books-api

Another API that I found that could be useful is the [Open Library](https://openlibrary.org/dev/docs/api/subjects). This API also allows me to search by subject. However, this API claims to be experimental and that things might change. I'm not sure if it's a reliable option. This API doesn't seem to have any constraints for amount of times being called. An advantage of the Open Library is that I can search for the subject by name, which could be more efficient. I was also able to create a successful connection using Postman.

Included an example of searching for the 'mystery' subject: 
<img width="1277" alt="Screenshot 2024-09-16 at 3 40 21 AM" src="https://github.com/user-attachments/assets/82d27fed-dc6c-4d80-8aea-ddba9a9e4e02">

I will continue to do more research/testing to decide which API would be the best fit for the project. 

## Flutter vs React Native 
I haven't fully decided yet - discuss with Professor Obermyer. I read on Reddit that Flutter is better for building and more user friendly, but that React teaches users skills that are good for the industry. I read that the ecosystem is clunky and hard to use. 

I just emailed Professor Malone to get her thoughts - waiting for her response.

# Week 4 Blog 
This week, I focused on cleaning up my NFRs and FRs. I added the T-shirt sizes and organizing them by priority. I also came up with a rough estimate of how many book clubs the app would need to handle. I googled the amount of GoodReads members and divided by 10 (which is the average size of a book club). I also researched an API that would give me book recommendations, but I couldn't find anything good. I will continue to search, but it seems like there are limited options. I found an NYT one that seemed good, but the API returns links that lead to NYT articles of the reviews. However, to read the articles, the user would need to have an NYT account. I don't like this because then not all users would have access to the reviews. 

Still researching between Flutter and React Native. Had a chat with Nick L and he gave me some good tips/advice. Will do some some quick tutorials in the next couple of days to finalize the decision. 

# Week 5 Blog
This week, I focused on getting a refresher on JavaScript and some exposure to ReactNative. I did the CodeAcademy 'Learn JavaScript' course, which claimed to be free. However, once I got about halfway through, it asked for payment. I couldn't finish the entire course, but I did feel like the half of the course I did gave me a good review of JavaScript. I looked through the ReactNative tutorial that Professor Malone sent me, and I found a good YouTube tutorial. It is kind of long, but it's a good detailed resource. 

I did run into an issue when I went to download ReactNative. It turns out that I also need to download XCode to get full functionality. I looked into going back to Flutter, but it seems like I would also need XCode. I'll continue to do research on this issue. 

I continued to look into the issue, and I found out that I can use the [Expo](https://expo.dev/) framework to build the app. However, from the research that I made, it seems like I still need to download XCode to be able to see my app. I think they call it an 'emulator'. I reached out to Nick to get his thoughts on this issue, and he referred to XCode as a 'necessary evil' (LOL). He did mention that I could use AndriodStudio and get away with not downloading XCode. However, I think if I want to deploy an iOS app, I might need XCode anyways. 

I was able to clone my repo locally and create a project on my desktop. I've also connected it to VSCode, but I would like to go over that and make sure I have everything set up correctly! 

If I do end up downloading XCode, I might use that instead of VSCode, but TBD.

# Week 7 
I ended up solidifying my decision to use ReactNative. I figured out how to set up ReactNative without having to download Xcode. I was also able to see my app on my phone, which I will be using for testing/looking at what I've done. I'm currently working on setting up the API and getting some communication. It's a little challenging to get used to the newish syntax, but similar to things I've seen before. The tutorial also helped. 

# Week 8 
This week, I worked on fully setting up my project (files & folders). I've also been working on creating tabs on the bottom of the screen of the app. I decided to do this first so that I can set up the organization of the app, and decide where I want the book recommendations to go. I'm thinking of having a home screen where the user will see their current book clubs, with a plus button on the bottom right to add a new one. Then, another page will allow users to browse for book recommendations. This other page will be accessed through the bottom tabs! 

# November
I continued to work on the bottom tabs and spent some time working on the design of the app. I brainstormed the structure of the app and how I want to set it up. I decided to have 2 bottom tabs: a home tab and an explore tab. The home tab will display all current book clubs and an add button on the bottom right to join a new book club. The explore tab will allow users to look up book recommendations based on a title of a book they liked, an author, or a genre (subject). 

I've also been thinking about the design of the app. I've settled on doing a blue theme (mostly baby blue) with a modern look and icons. All buttons will have rounded edges. 

I also started my outline for the final report. 

I also had some issues with the version of Expo and I had to spend some time fixing it. A couple weeks later I had another issue with it, so I spent some more time fixing it. I just updated it through terminal on VScode.
