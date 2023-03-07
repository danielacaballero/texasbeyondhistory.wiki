This section will include all the preliminary steps before getting to the workflow
### Installing Git
Download Git for Windows if you do not already have it. You should use all the default configurations.

[https://git-scm.com/downloads](https://git-scm.com/downloads)

### Install Git LFS
What is Git LFS?

Git LFS or Git Large File Storage is an extension that help with working with large files such as images. It replaces the actual file with a ***pointer***.  This essentially allows the file to be stored in a remote server instead of on the computer hard drive. Hence the name pointer, it “points” to the location on the server where the image is.

Without Git LFS

<img width="504" alt="image" src="https://user-images.githubusercontent.com/103849472/223512293-4c4e1097-799d-4a7b-992a-3e078bedd494.png">



The “Git Repository” is the file directory on your computer. Say there are three files in your directory and each of them take up disk space. Now image having hundreds of files, your disk drive would be filled much more quickly!



With Git LFS

<img width="537" alt="image" src="https://user-images.githubusercontent.com/103849472/223513205-5212d9f5-8fc7-4ef9-8f38-98b529fa1064.png">


### Step 1
Download git LFS extension from website

https://git-lfs.com/

![image](https://user-images.githubusercontent.com/103849472/223516255-3f6e19c4-72be-4e18-a954-3ec4cd5faa69.png)

### Step 2
Open windows Command Prompt from Windows Search

<img width="300" height="400" alt="image" src="https://user-images.githubusercontent.com/103849472/223516547-3a49b226-d28f-4121-a8b6-e40f61694f06.png">


Run the `git lfs install` command
![image](https://user-images.githubusercontent.com/103849472/223517276-71a821b7-6efa-4246-8d6b-2662082b1521.png)

### Clone the Repository
(aka get Texas Beyond History project files)

Like I mentioned above, the repository is all the files of the project. A ***remote*** repository has all the code files that exist on GitHub, it is remote because it exists online and anyone can see it. A ***local*** repository is the code files for the project on your computer that only you have access to. We will see why these two are important later on.