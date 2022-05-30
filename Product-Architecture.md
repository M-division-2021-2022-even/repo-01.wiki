# Product Architecture

* ## function clustering

### * identified subsystem

1. coin handling
2. pen handling
3. indication

## interaction details

|sl no.| interaction | detail |
|-------|------------|---------|
| 1.|energy interaction|     |
| 1.|data interaction|     |
| 1.|material interaction|     |

# interaction with coin handling(subsystem 1)

|user input| subsystem 2 | subsystem 3 |
|-------|------------|---------|
| energy interaction|   |     |
|data interaction|  Yes   |     |
|material interaction|     |    |

# interaction with pen handling(subsystem 2)

|user input| subsystem 1 | subsystem 3 |
|-------|------------|---------|
| energy interaction|     |     |
|data interaction|     |     |
|material interaction|     |    |

# interaction with dispensing

|user input| subsystem 2 | subsystem 1 |
|-------|------------|---------|
| energy interaction|     |     |
|data interaction|     |     |
|material interaction|     |    |