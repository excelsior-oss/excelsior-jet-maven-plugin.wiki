## Windows Version-Information Resource Configurations

On Windows, the plugin automatically adds a
[version-information resource](https://msdn.microsoft.com/en-us/library/windows/desktop/ms646981%28v=vs.85%29.aspx)
to the resulting executable. This can be disabled by specifying the following
configuration:

`<addWindowsVersionInfo>false</addWindowsVersionInfo>`

By default, the values of version-information resource strings are derived from project settings.
The values of `<product>` and `<vendor>` configurations are used verbatim as
`ProductName` and `CompanyName` respectively;
other defaults can be changed using the `<windowsVersionInfo>` configuration section
that has the following parameters:

  * `<version>`*`version-string`*`</version>`

    Version number (both `FileVersion` and `ProductVersion` strings are set to this same value)

    **Notice:** unlike Maven `${project.version}`, this string
    must have format `v1.v2.v3.v4`, where vi is a number.
    The plugin would use heuristics to derive a correct version string from the specified value
    if the latter does not meet this requirement,
    or from `${project.version}` if this configuration is not present.

  * `<copyright>`*`legal-copyright`*`</copyright>`

    `LegalCopyright` string, with default value derived from other parameters

  * `<description>`*`executable-description`*`</description>`

    `FileDescription` string, default is `${project.name}`
