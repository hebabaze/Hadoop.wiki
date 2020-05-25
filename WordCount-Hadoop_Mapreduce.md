##  1. Create Mapper script
 `$ nano mapper.py`

**> Add the following code**
```
#!/usr/bin/python3
import sys
for line in sys.stdin:
    line=line.strip()
    words=line.split(",")
    for word in words:
      print('%s'%word ,1)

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
import sys
current_word=None
current_count=0
for line in sys.stdin:
  line=line.strip()
  word,cnt=line.split('\t',1)
  cnt=int(cnt)
  #print(word,cnt)
  if current_word==word:current_count+=cnt
  else :
      if current_word:
        print(current_word,current_count)
      current_word=word
      current_count=1
print(current_word,current_count)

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


 
