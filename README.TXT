Project: weblog-analyzer
Aothors: David J. Barnes and Michael Kölling

This project is part of the material for chapter 7 of the book

   Objects First with Java - A Practical Introduction using BlueJ
   Seventh edition
   David J. Barnes and Michael Kölling


Purpose of project: To provide an illustration of the use of arrays.
How to start this project: Create a LogAnalyzer object.

The LogfileReader expects to read a file, weblog.txt,
containing lines of data in the format:

    year month day hour minute

month values are in the range 1-12 and day values in the range 1-31.
If the sample file cannot be found, the reader will create some simulated
data. Alternatively, use the LogfileCreator to create some random data.
Use its createFile method to give a file name and the number of entries
to create.

PART 1:

1.
2.
3.
4.
5.
6.
7.
8.
9.
10.
11.
12.
13.
14.
15.
public int busiestHour(){
   int busiest = 0;
   for(int hour = 1; hour < hourCounts.length; hour++){
      if(hourCounts[hour] >= hourCounts[busiest]){
         busiest = hour;
      }
   }
}

16. 
public int quietestHour(){
 int quietest = 0;
   for(int hour = 1; hour < hourCounts.length; hour++){
      if(hourCounts[hour] < hourCounts[quietest]){
         quietest = hour;
      }
   }
}

17. The biggest one amongst them.
18. 
public int busiestHours(){
   int tooBusy = 0;
   int twoBusiestCounts = hourCounts[0] + hourCounts[1] ;

   for(int hour = 1; hour < hourCounts.length-1; hour++){
      int twoHoursCounts = hourCounts[hour] + hourCounts[hour+1] ;
      System.out.println(twoHoursCounts);
      if(twoHoursCounts >= twoBusiestCounts){
         tooBusy = hour;
         twoBusiestCounts = twoHoursCounts;
      }
   }
   return tooBusy;
}
