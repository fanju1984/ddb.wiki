# Lecture Notes (Fall 2017)

## Introduction
  * [00-Welcome.pptx](https://github.com/fanju1984/ddb/blob/master/Fall%202017/Slides/00-Welcome.pptx)
  * [01-Introduction.pptx](https://github.com/fanju1984/ddb/blob/master/Fall%202017/Slides/01.%20Introduction.pptx)

## Distributed Database Design
  * [02. Distributed Database Design-1.ppt](https://github.com/fanju1984/ddb/blob/master/Fall%202017/Slides/02.%20Distributed%20Database%20Design-1.ppt)
  * [02. Distributed Database Design-2.pptx](https://github.com/fanju1984/ddb/blob/master/Fall%202017/Slides/02.%20Distributed%20Database%20Design-2.pptx)

## Query Processing 

  * [Overview of Query Processing](https://github.com/fanju1984/ddb/blob/master/Fall%202017/Slides/03.%20Overview%20of%20Query%20Processing.pptx)
  * [Query Decomposition and Localization](https://github.com/fanju1984/ddb/blob/master/Fall%202017/Slides/04.%20Query%20Decomposition%20and%20Localization.pptx)

* [Query Optimization (1/3)](https://github.com/fanju1984/ddb/blob/master/Fall%202017/Slides/05.%20Query%20Optimization-1.pptx)
* [Query Optimization (2/3)](https://github.com/fanju1984/ddb/blob/master/Fall%202017/Slides/05.%20Query%20Optimization-2.pptx)
* [Query Optimization (3/3)](https://github.com/fanju1984/ddb/blob/master/Fall%202017/Slides/05.%20Query%20Optimization-3.pptx)

## 04. Transaction Management
* [Transaction Management](https://github.com/fanju1984/ddb/blob/master/Fall%202017/Slides/06.%20Transaction%20Management.pptx)

## 05. Distributed Concurrency Control
* [Seralization Theory](https://github.com/fanju1984/ddb/blob/master/Fall%202017/Slides/11.%20Distributed%20Concurrency%20Control.pptx)
* [Pessimistic Approaches](https://github.com/fanju1984/ddb/blob/master/Fall%202017/Slides/11.%20Distributed%20Concurrency%20Control%20-%202%20of%203.pptx)
* [Optimistic Approaches](https://github.com/fanju1984/ddb/blob/master/Fall%202017/Slides/11.%20Distributed%20Concurrency%20Control%20-%203%20of%203.pptx)

## 06. Distributed DBMS Reliability

* [Local Reliability Protocols](https://github.com/fanju1984/ddb/blob/master/Fall%202017/Slides/12.%20Distributed%20DBMS%20Reliability%20-%201%20of%203.ppt)
* [2PC with Site Failure](https://github.com/fanju1984/ddb/blob/master/Fall%202017/Slides/12._Distributed_DBMS_Reliability_-_3_of_3.pptx)

# Course Project
* [Project Kick-off](https://github.com/fanju1984/ddb/blob/master/Fall%202017/Slides/CourseProject.pptx)
* [Example Benchmark](https://github.com/fanju1984/ddb/blob/master/Fall%202017/Project/benchmark.doc)
* [Evaluation Form](https://github.com/fanju1984/ddb/blob/master/Fall%202017/Project/DDBEvalForm2017.doc)
* Mid-term reports:
  * Group 1 (Team Leader: Chuanwen Li): [report](https://github.com/fanju1984/ddb/blob/master/Fall%202017/Project/midterm/minterm-report-li.pptx)
  * Group 2 (Team Leader: Guodong Jin): [report](https://github.com/fanju1984/ddb/blob/master/Fall%202017/Project/midterm/midterm-report-jin.pdf)
* Project Reports from Tsinghua Univ: [here](https://github.com/fanju1984/ddb/tree/master/Fall%202017/Project/Project_Ref)
* Sample Data: 
  * ASG (eno char(20), jno char(20), resp char(20) not null, dur int not null) [sample](https://github.com/fanju1984/ddb/blob/master/Fall%202017/Project/sample_data/asg.tsv)
  * EMP (eno char(20) primary key, ename char(100) not null, title char(100)) [sample](https://github.com/fanju1984/ddb/blob/master/Fall%202017/Project/sample_data/emp.tsv)
  * JOB (jno char(20) primary key, jname char(20) not null, budget float not null, loc char(20) not null) [sample](https://github.com/fanju1984/ddb/blob/master/Fall%202017/Project/sample_data/job.tsv)
  * SAL (title char(100) primary key, sal float not null) [sample](https://github.com/fanju1984/ddb/blob/master/Fall%202017/Project/sample_data/sal.tsv)

# Course Project Evaluation
* [Evaluation Document](https://github.com/fanju1984/ddb/blob/master/Fall%202017/Project/eval_benchmark/Benchmark_Documentation(Student).doc)
* [Evaluation Data](https://github.com/fanju1984/ddb/blob/master/Fall%202017/Project/eval_benchmark/eval_db.zip)
* [Evaluation Form](https://github.com/fanju1984/ddb/blob/master/Fall%202017/Project/eval_benchmark/DDB%E5%AE%9E%E9%AA%8C%E6%A3%80%E6%9F%A5%E5%8D%95.docx)

# Reading List
## Distributed Database Design
  * S. Kadambi, J. Chen, B.F. Cooper, D. Lomax, R. Ramakrishnan, A. Silberstein, E. Tam, H. Garcia-Molina. _Where in the World Is My Data?_ Proc. of the VLDB Endowment, 2011 [[PDF](http://www.vldb.org/pvldb/vol4/p1040-kadambi.pdf)]