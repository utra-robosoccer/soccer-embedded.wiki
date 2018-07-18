## GUIDELINES
* Use namespaces for highest level modules
* Define module-specific constants within namespace in source file
* Use headers only for prototypes, declarations, and includes
* Modules need to self-initialize within their own namespace
* Modules should send "Initialization Complete" notifications to the Default Task and block
* Default Task unblocks modules as needed

Microsoft page on creating C++ libraries: https://msdn.microsoft.com/en-us/library/ms235627.aspx?f=255&MSPPError=-2147217396