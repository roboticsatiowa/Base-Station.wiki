## Project Structure

[home](home)

When you first open one of our projects, you will find a plethora of files. At first this might seem intimidating but you'll quickly realize that many folders serve a very small purpose and can be ignored

Here is an example of what our rover repository looks like.

.\
├── bin/\
├── build/\
├── install/\
├── install.sh\
├── LICENSE\
├── log/\
├── README.md\
└── src/

In this case the root of the project is signified with a dot (this convention is commonly used to represent your current directory)
and each of files are listed below. Notice how some of these files end with a /. This indicates the file is a directory (or a folder) and contains more files within.

Many of these files directories be ignored. build/, install/, and log/ are all automatically generated when the project is built and should never be modified directly.

bin/ (short for binaries) is a naming convention for a folder that contains binary executables although in practice it is used for other things such as scripts and commands. It contains various scripts that can be executed to automate otherwise tedious tasks in the development of the project.

install.sh is a script which performs many tasks, but essentially prepares your system with the necessary tools and libraries to be able to run this project

README.md and LICENSE are both simply text files which can be read in any text editor

Finally, the most important of all is src/ (short for source or source code). This directory contains all of our ROS2 packages that perform the heavy lifting of our application. Each package performs various individual tasks during the rovers operation.