We would need a python code to create a csv file for edges of network graph.
I think the pseudo code for that would look something like this:
source = authorid
for target
	if sk="null"
		target=" " //thread creator
	else if sk does not contain "-"
		if(commentthread_id==_id)
			target=author_id	//comment in a thread
	else if sk contains "-"
		if(object_id(before "-")==_id)
			target=author_id      //reply to a particular author's comment
I am working on the python code for the same.
What do you think?