# Exporting all data in the database

```cmd
export
  -l http://host/alias
  -d Database
  -u admin
  -p password
  -o "OUTPUT_FILE_PATH.innpkg"
  --multiple
  --clean
  -f "XML_DESCRIBING_WHAT_TO_EXPORT.xml"
```

# Difference between git commits

Creates a package that applies the changes between two commits.

```cmd
diff
  --base "git:///BASE_REPO_PATH?path=FOLDER_IN_REPO&commit=SHA_OF_COMMIT"
  --outputfile OUTPUT_PATH.innpkg
  --ours "git:///BASE_REPO_PATH?path=FOLDER_IN_REPO&commit=SHA_OF_COMMIT"
```