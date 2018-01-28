We would need a python code to create a csv file for edges of network graph.<br>
I think the pseudo code for that would look something like this:<br>
source = authorid<br>
for target<br>
	if sk="null"<br>
		target=" " //thread creator<br>
	else if sk does not contain "-"<br>
		if(commentthread_id==_id)<br>
			target=author_id	//comment in a thread<br>
	else if sk contains "-"<br>
		if(object_id(before "-")==_id)<br>
			target=author_id      //reply to a particular author's comment<br>
I am working on the python code for the same.<br>
What do you think?