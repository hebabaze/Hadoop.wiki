##  1. Create Mapper script
 `$ nano mapper.py`

**> Add the following code**
```
#!/usr/bin/python3
import sys
# input comes from STDIN (standard input)
for line in sys.stdin:
    #remove leading and trailing whitespace
    line = line.strip()
    #split the line into words
    words = line.split()
    #increase counters
    for word in words:
        #write the results to STDOUT (standard output);
        #what we output here will be the input for the
        #Reduce step, i.e. the input for reducer.py
        #tab-delimited; the trivial word count is 1
        print ('%s      '%word, 1)
```
**> Make the file executable**
    
     chmod +x mapper.py

###  Test your script
* > exemple 

    `echo "Maroc Algerie Tunisie algerie Maroc" | ./mapper.py`
* > Result Should be Like 

      
        Maroc    1
        Algerie  1
        Tunisie  1
        algerie  1
        Maroc    1 


##  2. Create Reducer script 
     nano reducer.py 
**> Add the following code**
```
#!/usr/bin/python3
from operator import itemgetter
import sys
current_word = None
current_count = 0
word = None
# input comes from STDIN
for line in sys.stdin:
    # remove leading and trailing whitespace
    line = line.strip()
    # parse the input we got from mapper.py
    word, count = line.split('\t', 1)
    # convert count (currently a string) to int
    try:
        count = int(count)
    except ValueError:
        # count was not a number, so silently
        # ignore/discard this line
        continue
    # this IF-switch only works because Hadoop sorts map output
    # by key (here: word) before it is passed to the reducer
    if current_word == word:
        current_count += count
    else:
        if current_word:
            # write result to STDOUT
            print( '%s\t%s' % (current_word, current_count))
        current_count = count
        current_word = word
# do not forget to output the last word if needed!
if current_word == word:
    print ('%s\t%s' % (current_word, current_count))
```
**> Make the file executable**
    
     chmod +x reducer.py

###  Test your script
* > exemple 

    `echo "Maroc Algerie Tunisie algerie Maroc Algerie" |  ./mapper.py | sort -k1,1 |./reducer.py`
* > Result Should be Like 
```
     algerie 1
     Algerie 1
     Maroc   2
     Tunisie 1
```

## 3. Execute  the Python Code on Hadoop :

* create a texte file (fil.txt for exemple) with some texte. 
* create input and output directorys in hadoop filesystem  with command :

         hadoop fs -mkdir /py_input
         hadoop fd -mkdir /py_outpux
* start Hadoop services : 

         start-all.sh

* put the file  in hadoop filesytem with the commande:

        hdfs dfs -put fil.txt /py_input


### Run the MapReduce job
 **_in one line execute this Command_**

     hadoop jar  /usr/local/hadoop/share/hadoop/tools/lib/hadoop-streaming-3.2.1.jar -mapper mapper.py -reducer reducer.py 
    -input /py_input/* -output /py_outpux
  * varify the result with : 

    hdfs dfs -ls / 
* you should find the `py_outpux` created 
* show the content of py_outpux : 
     
   `hdfs dfs -ls /py_outpux`

* you should find two fils : _/py_outpux/part-00000_ and _/py_outpux/_SUCCESS_ in witch the result is stocked 
* show result with the command : 
   
      hdfs dfs -cat /py_outpux/_SUCCESS

   
***
Note if you Have any problem with the jar file hadoop-streaming-** : locate it with this command 

   `sudo find / -name "hadoop-streaming-*"`


 
