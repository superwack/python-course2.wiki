# WEEK 2: USING PYTHON TO INTERACT WITH THE OS 

# Reading & Writing files

## Reading files


#### To open a file on the computer called spiders.txt :

file = open("spiders.txt")

#### . 

print(file.readline())

#### Read one line of the file. Each time it's called, it'll read the next line.
 
print(file.read())

#### Read the rest of file. Starts reading from wherever we are. We access file and will maintain access

file.close()

#### Closes file. Good practice to do this. Limited number of resources to do this.
#### If multiple processes are running, it runs a race condition. 

with open("spiders.txt") as file:
    print(file.readline())

#### With blocks will only access file while in the with block. You initialize it as a variable with the "as" command
#### then print a line
#### using OPEN outside of WITH block will make a file accessible in the full code until closed
