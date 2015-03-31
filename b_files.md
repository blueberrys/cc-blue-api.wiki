### File Management

Simplifies file reading, writing, etc.

***

#### write(path, data)
Writes data to file at path.

#### read(path)
Reads and returns data from file at path.

#### hasData(path, data)
Returns whether the file at path contains specific data.

#### createAppend(path, data)
Appends data to file, creates new if needed.

#### removeData(path, data)
Removes specific data from file.

#### trimLuaExtFile(file)
Removes .lua extension of a file.  
Useful for loading api's.  

#### trimLuaExtDir(dir, recursive)
Removes .lua extension of all lua files in dir.