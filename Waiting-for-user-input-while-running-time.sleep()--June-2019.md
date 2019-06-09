I spent an extended time looking for ways to allow for a graceful exit while waiting the 10 minutes between API calls.  I decided to just forget this, since not really necessary.  There are ways to do it with threading, Pygame, etc.  But I will be running it from Pycharm, so can just stop after I start execution.  This seems like a trivial problem when using other Python modules, but not a straight forward simple way in the basic library as far as I can tell.

09 Jun 2019 - Current problem is that my output file is being created, but nothing is being written to the file.  After doing some testing, I used a with open statement to handle writing lines to a file.  when I used the following test code and allowed the loop to complete, it writes to the file just fine.  If I interrupt the execution at some point in the for loop, then NONE of the previous writes are executed.

with open("testfile.txt", "a"):
     for n in range (0,20):
          time.sleep(1)
          wr.write("Test string")

Solution:   ### This worked...when the program is interupted, the previous writes still take.
import time

for n in range(1, 20):
    with open('testfileB.txt', 'a') as wf:
        time.sleep(0.5)
        wf.writelines("loop# {} \n".format(n))
        print("loop# {} \n".format(n))