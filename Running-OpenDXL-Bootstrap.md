Once the OpenDXL Bootstrap Application has been installed it can be executed using the following command line:

`python -m dxlbootstrap <template-name> <template-configuration-file> [output-directory]`

The arguments are detailed in the table below:

| Name | Required | Description |
| -----|----------| ------------|
| template-name | yes | The name of the template to use for generation ("application-template", etc.). Running the bootstrap application without any parameters will list the supported templates. |
| template-configuration-file | yes | The file used to specify the settings to use for the particular generation |
| output-directory | no | The directory in which to output the generated project (directories and related files). If not specified, defaults to the current directory. |

For example:

`python -m dxlbootstrap application-template config/application-template.config myapp-output`
