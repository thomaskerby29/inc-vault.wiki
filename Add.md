# Add
The `add` command will add a file to your locker. To do this, type add into the command line interface and select the file you want to add to your locker.

# Process
After using the command a file explorer window will open in you C:\ drive.
![image](https://user-images.githubusercontent.com/63968823/235885445-2d30c5ed-3db1-4ffc-a2c0-3255c53c1bc3.png)

Select the file you want to add and click open. The following process occurs:
1. The file name and extension are recorded
2. The file is moved to the locker folder
3. You are asked if you want to have a second password for the file
4. Your response is recorded
5. A salt is generated and stored
6. Your password and salt are combined and hashed
7. Hash output is used to encrypt the contents of your file