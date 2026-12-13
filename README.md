# Gradebook report

[![Built on QuiddityML](https://img.shields.io/badge/Built%20on-QuiddityML-e8b44a)](https://quiddityml.com)

A gradebook stores each student's scores, while a teacher wants the averages, the top student and the students who need help. Write the loops that work out all three and print a report.

## What I found

Cy came out on top with an average of 91.7 (honors), while Dee (54.7) and Fay (59.7) are the students below 60 (fail). Fay has an average of 59.7 (her individual score list isn't shown in the output), and if averages were rounded to whole numbers before comparing to 60, 59.7 would round up to 60—changing Fay's label from fail to pass while Dee (54.7 $\rightarrow$ 55) would still fail. Among the passing students (Ana at 86.3, Bo at 65.0, and Eli at 64.0), you can spot the one with a single score below 60 by checking their raw score lists in gradebook for a low score balanced out by higher ones.

## What I built

Your loops average each student's scores, find the top student, flag the averages below 60 and print one labeled line per student.

## Skills

- For loops
- Conditionals
- Dictionaries
- f-strings

## Run it

```bash
pip install -r requirements.txt
jupyter notebook project.ipynb
```

---

Built step by step on [QuiddityML](https://quiddityml.com), the ML course where you learn by building. Python for ML, Unit 8: Control Flow.
