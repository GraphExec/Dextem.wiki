
# Dextem.Build



## Program

Meant to run Post-build, Dextem.Build is a console application that uses the default Dextem API to create a markdown file based on a project's XML Documentation file.



### Main(args)

Produce a markdown file with the given name and xml documentation output.

###### Parameter
| Name | Description |
| ---- | ----------- |
| args | *System.String[]*<br>Required arguments for Dextem.Build. Read Remarks for argument details. |

###### Remarks

 Dextem.Build.exe is meant to run as a Post-Build event. It can also be started from the command prompt. <br> <br> `Dextem.Build.exe [XmlDocumentationFile] [MarkdownFile]` <br> <br> **`XmlDocumentationFile`** The xml documentation file from which markdown content should be retrieved <br> **`MarkdownFile`** The markdown file to generate <br> <br> Examples: <br> `Dextem.Build.exe MyProject.xml MyProject.md` <br> `Dextem.Build.exe $(TargetDir)$(ProjectName).XML $(ProjectName).md` <br> 

