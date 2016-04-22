Welcome to the thread-profiler wiki!

## Objectives ##

• Learn how to use Java Threads and Profiling Libraries

## Overview ##

In this assignment you will be writing three algorithms: simple addition, brute
force prime factoring, and a median algorithm. The algorithms themselves
should be relatively simple (for the second and third algorithms, I recommend
writing a few unit tests to make sure that the core part of the algorithm is
correct). Ultimately the three algorithms will be put into infinite loops and run
indefinitely inside of their own threads.

Your task is then to profile the 3 algorithms. Which of the three algorithms
spends most of it’s time in user mode (i.e. doing the actual work the algorithm
requires)?

Important: When you submit this program, list in order in the comments
of the assignment the most time spent in user mode, the middle, and the least.
Instructions

1. Write a Java class which implements Runnable named SimpleAddition.
• This class will rename any thread running this class “Simple Addition”

• This class’s run method will generate two integers values at random,
add them, and print the result to System.err. This will be in an
infinite while loop.

2. Write a Java class which implements Runnable named MedianFinder.

• This class will rename any thread running this class “Median Finder”

• This class’s run method will generate an ArrayList containing 100,000
to 200,000 random values, sort them, then determine the median, and
print the result to System.err. This will be in an infinite while loop.

3. Write a Java class which implements Runnable named PrimeFactor.

• This class will rename any thread running this class “Prime Factor”

• This class’s run method will generate a value between 100,000 and
200,000, then use a brute force algorithm to determine if the value is
prime. If it is prime, the algorithm prints “d is prime” to System.err
(else, print “d is not prime” to System.err). This will be in an
infinite while loop and d should be replaced with the number being
tested.)

4. Write an Application class which will contain main. This class will do the
following.

• The main method will start the threads for each of the above three
Runnable classes.

• The main method should collect all running threads in the application.
Using ManagementFactory.getThreadMXBean(), store a ThreadMXBean
bean object. Using bean, call bean.getAllThreadIds() to get
an array of all currently active thread ids.

• The main method will publish a table of values for each thread currently
running in this Java application. This will be in an infinite
while loop and will pause for two seconds after displaying the table.
(I’ve X’ed the results of this table.)

For each thread, some information comes directly from the bean and
other information comes from ThreadInfo. To get the ThreadInfo object
out of bean, use ThreadInfo info = bean.getThreadInfo(threadID);