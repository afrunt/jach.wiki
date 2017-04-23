## How to read the ACH document?
To read the document from input stream you simply need to:
```java
ACH ach = new ACH();
InputStream is = ...;
ACHDocument document = ach.read(is);
```
Same method is overloaded for string parameter, so you can read your document from string as well:
```java
ACH ach = new ACH();
String documentString = ...;
ACHDocument document = ach.read(documentString);
```
## How to write the ACH document back to text representation?
To write the document to string
```java
ACH ach = new ACH();
ACHDocument document = ...;
String documentString = ach.write(document);
```
To write the document to output stream:
```java
ACH ach = new ACH();
ACHDocument document = ...;
OutputStream os = ...;
ach.write(document, os);
```
## How to disable validations during document writing?
```java
ACH ach = new ACH()
            .setFailWritingOnWrongValues(false);
```