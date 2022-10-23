### Creating a new file with vi

Let's say, timer.sh is the file name. 
**bash-3.2$** vi timer.sh


### Saving a file in vi

* Press **esc**
* Type **:wq**
* Press **Enter**

### Editing a file in vi

Let's say, timer.sh is the file name. 

To open the file:
**bash-3.2$** vi timer.sh 

* Type **i** 
You will see the -- INSERT -- prompt at the bottom of the doc  
* Use the arrow keys to move your cursor
* Make the edits
* Press **esc**
* Type **:wq**
* Press **Enter**


### Making a shell program executable 

Let's say, timer.sh is the file name. 
**bash-3.2$** chmod +x timer.sh

This needs to happen just once. So if we create a script, make it executable, go back and edit it, we do not need to make it executable again before running it. 


### Running a shell program from the terminal

Let's say, timer.sh is the file name. 
bash-3.2$ ./timer.sh

Note: No space between ./ and the file name. 