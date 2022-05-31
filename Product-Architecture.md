# Product Architecture

* ## function clustering
![Screenshot (72)](https://user-images.githubusercontent.com/105095724/170944859-d50e894a-ef49-4a0b-8fc7-c3ece0e6f44c.png)


### * identified subsystem

1. coin handling
2. pen handling
3. indication

## interaction details

|sl no.| interaction | detail |
|-------|------------|---------|
| 1.|spatial interaction|  spatial means contact of one subsystem with another   |
| 1.|data interaction|Signals such as beep and light are given after dispensing.     |
| 1.|material interaction| There is no change of matter in between the subsystems    |

# interaction with coin handling(subsystem 1)

|user input| subsystem 2 | subsystem 3 |
|-------|------------|---------|
|spatial interaction|Yes   | Yes    |
|data interaction|  Yes   |  Yes   |
|material interaction|  Yes   | No   |

# interaction with pen handling(subsystem 2)

|user input| subsystem 1 | subsystem 3 |
|-------|------------|---------|
|spatial interaction|Yes     | Yes    |
|data interaction| Yes    |  Yes   |
|material interaction| Yes    |No    |

# interaction with dispensing

|user input| subsystem 2 | subsystem 1 |
|-------|------------|---------|
|spatial interaction|  Yes   | Yes    |
|data interaction| Yes    |  Yes   |
|material interaction| No    |No    |