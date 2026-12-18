# Data Structures: Programming

**CIS 055 · San José City College** · 11 labs and projects

Each project has its own lowercase, hyphenated folder. The index follows the course schedule, so skipped numbers are weeks without a separate repository. These are the coursework snapshots prepared for this portfolio.

## Course index

| Week | Exercise |
| :---: | --- |
| 02 | [Git and project setup](week-02-lab/) |
| 03 | [Input and numeric conversion](week-03-lab/) |
| 03–04 | [Calculator project](week-03-04-project-chavvi-calc/) |
| 06 | [Arrays](week-06-lab/) |
| 07 | [Counting sort on generated integers](week-07-lab/) |
| 07 | [Insertion sort](week-07-project-lovelace-cupcakes/) |
| 08 | [Undo and redo stacks](week-08-project-undo-redo/) |
| 09 | [Singly linked lists](week-09-lab/) |
| 10 | [Countdown data processing](week-10-lab/) |
| 10 | [Egyptian pyramids data project](week-10-project-egyptian-pyramids/) |
| 11 | [River data processing](week-11-lab/) |

The unlabeled Week 3 input lab is grouped here based on its week title and shared Maven layout.

## Run a project

Enter the folder with that exercise’s `pom.xml` before building or running it. Each Maven project is independent and retains its original compiler settings. Use **JDK 17** with Maven, then run `mvn test`. The original projects target Java 7; JDK 20 and newer no longer support that compiler target. If you have multiple JDKs installed, use `mvn -v` to confirm Maven is using JDK 17. Run exercises that read local JSON from the same project folder.

Generated build output and machine-specific editor settings were left in the originals rather than imported.
