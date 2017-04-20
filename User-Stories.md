This section will cover several use cases that the development team implemented. The planning was reflected on and recorded on during Project 5. To do so, we used "planITpoker" to set up each element of the user story. We used planITpoker to write out each user story, and added "story" elements for each sequential part that helped achieve the use case. Each user story includes the sections: description, estimation, assumptions, refinement of estimates, implementation, and completion time. Below are five examples of full user stories.

**User Story 1: Featured Artist**

Description: In order to improve the splash page, the development team chose to feature an artist that is currently in the database.

Estimation: one hour

Assumptions: We would need to manually select the artist, as well as choosing the correct pages and elements to change.

Discussion: The elements we will choose to include are the artist Bio, artist Twitter, and recent video. The page we must edit is only the splash page. However, we must worry about the formatting of our widgets, and acquiring the embedded html widget code for the Twitter and Youtube parts.

Refine the estimates: We think the time will be near an hour. Acquiring the code and injecting the code will be simple, but we must work on how to format the 'featured artist' page, which will mess with our css code. This will take test commits and a trial and error session.

Implementation:
1. Gather Bio from Wiki. Twitter code from Twitter pages, and YouTube video from the embed option.
2. Inject these into the index.html page.
3. Review and refine the formatting.

Completion Time: 45 minutes

**User Story 2 - Sorting Number of Shows**

User Story 2: In Project 4, a requirement is to add sort-ability into our model tables. Thus, we want to add sorting, especially being able to sort the number of shows artists have played.

Estimation: one hour

Assumptions: To complete this function, we need to find a way to sort a column of an html table. Also, we must make sure our data is in a sort-able unit.	

Discussion: After research, we chose to implement DataTables from Bootstrap. DataTables is a package within Bootstrap that not only edits the visual effects of tables within the body, but the functions of the tables as well. Furthermore, with DataTables, we do not have to worry only sorting one column. The default package of DataTables makes the entire table sortable.	

Refine the estimates: We stick to the one hour estimate. The estimated implementation steps will push the time, as well as needing to copy the process over to the other model pages.	

Implementation:	
1. Rewrite the table to the desired format.	
2. Inject the Bootstrap DataTables.	
3. Test the sorting functionality on the 'Artist' page.	
4. Debug if necessary.	
5. Repeat the process for the other model pages.

Completion Time: about one hour

**User Story 3 - Linking icons to Artist Wikipedia**

User story 3: The group wanted to added an external link to each artists pages corresponding Wiki Page.

Estimation: 45 minutes

Assumptions: We need to pick somewhere to link it, we have data from the artist's Wiki page already.	

Discussion: On our table, we have an icon at the far left column. This column currently only adds a visual icon to the table, and makes it look nice. However, we can program each logo to direct as a hyperlink. In this case, we will embed the corresponding artist's Wiki Page as the URL.	

Refine the estimates: Now that we have selected where and what to inject, we can have a closer estimate to the completion time. We estimate closer to 30 minutes because there are only a repeated steps to complete this user story.	

Implementation:	
1. Gather Wiki url for each artist.
2. Go onto the artists model page.
3. Embed each button as a clickable url.
4. Insert the corresponding Wiki url.

Completion time: 35 minutes

**User Story 4 - Add Details to Venues**

User Story 4 - Pertaining to Project 3, this story details filling the field attributes that will be displayed to users in the venue model page and individual venues pages.	
Estimation: 2.5 hours

Discussion: Since we have the overall structure of our models and instances created, these next steps start to fill in what our model and specific pages for venues will be. We selected to add location, sponsor, capacity, and number of sets as attributes to venues. In this case, a venue can be treated similarly to a Festival for some instances.	

Refine the estimates: 2.5 hours should be close to the amount of time it takes to fill all the necessary pages.	

Implementation:	
For the venue model page:	
1. Create the page, with the navigation and body.	
2. Embed a table	
3. Input the correct values for each venue and its attributes.	
For each venue page specifically:	
1. Copy a blank version of the navigation template.	
2. Due to the access level being in a lower folder, change the navigation html to "../sets/xxx" to compensate the route needed to go up a folder first to find our linked sets to each venue	
3. Write the venue attributes in a top down format.	
4. Embed pictures for venue.	
5. Embed links to sets played on each venue.

Completion Time: 3 hours

**User Story 5 - Embed a Video Corresponding to Set**

User Story 5 - This story takes place in Project 3. After doing a story similar to user story 4 for sets, we were looking for one more feature to implement in the sets model and pages. Thus, we chose embedding a live performance pertaining to each set.	

Estimation: one hour	

Assumptions: We want the video to be visible. But for the models page, we do not want to overflow or mess with the visibility of the page.	

Discussion: In order to compensate for the formatting issues, we will insert Javascript button to hide the video, and show it on user requrest. However, after testing, we ran into issues with the Javascript button and DataTables colliding.	

Refine estimates:	
This user story look longer to implement, or essentially took time to fix during Project 4.	

Implementation:	
In Project 3:	
1. Navigate to the model sets page and each set page	
2. Embed the corresponding Youtube video.	
3. Inject a Javascript function that makes the video appear on button click.	

In Project 4, the buttons stopped working after installing DataTables. To fix:	
1. Identify the tags that corresponded to the original Javascript button	
2. Edit the tag to be compatible to DataTables Javascript buttons.	
3. Fix the button issues in the other tables rows.	
 
Completion Time: 4 hours