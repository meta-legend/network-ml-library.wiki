# File

`ML::File` is a set of cross-platform file and folder utilities built on
`std::filesystem`. Errors are reported to `std::cerr`; query methods return
sensible defaults on failure.

## Create and write

```cpp
void createFolder(std::string name);                    // single level
void createFolders(std::string path);                   // recursive (mkdir -p)
void createFile(std::string name, std::string content); // create or overwrite
void appendFile(std::string name, std::string content); // append to the end
void writeBytes(std::string name, const std::vector<unsigned char>& data); // binary
```

## Read

```cpp
std::string readFile(std::string name);                 // text, line-based
std::string readAll(std::string name);                  // exact bytes (binary-safe)
std::vector<unsigned char> readBytes(std::string name); // raw bytes
```

`readAll` preserves the file's exact bytes (no whitespace mangling) and is the
right choice for JSON, binary, or anything where exact content matters.

## Delete, copy, move

```cpp
void deleteFile(std::string name);
void deleteFolder(std::string name);            // recursive
void copyFile(std::string src, std::string dst);// overwrites dst
void moveFile(std::string src, std::string dst);// rename / move
```

## Listing and queries

```cpp
std::vector<std::string> listFiles(std::string folder); // names in a directory
bool exists(std::string name);
bool isFile(std::string name);
bool isDirectory(std::string name);
int  fileCharacterCount(std::string name);
long fileSize(std::string name);        // bytes, -1 if missing
long long lastModified(std::string name); // unix seconds, -1 if missing
```

## Example

```cpp
File f;

f.createFolders("data/cache");
f.createFile("data/note.txt", "hello");
f.appendFile("data/note.txt", " world");

std::cout << f.readAll("data/note.txt");   // "hello world"
std::cout << f.fileSize("data/note.txt");  // 11

for (const auto& name : f.listFiles("data"))
    std::cout << name << "\n";

// Binary, pairs well with Requests::download
auto bytes = f.readBytes("image.png");
f.writeBytes("copy.png", bytes);
```
