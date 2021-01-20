# To-Dos:
* Make better
* Turn into a personal utility module with fun different console gui and filtering functions

# Things to take into account when making a module
## Learned from NetworkingDSC module:

* use "common" as a file for basic broad utilities within the module


***


### pattern for imports and importing common in nested modules below - incorporates most of these files
> * .\NetworkingDsc\Modules\NetworkingDsc.Common\NetworkingDsc.Common.psm1
> * .\NetworkingDsc\Modules\NetworkingDsc.Common\en-US\NetworkingDsc.Common.strings.psd1
> * .\NetworkingDsc\Modules\DscResource.Common\0.9.3\en-US\DscResource.Common.strings.psd1
> * .\NetworkingDsc\Modules\DscResource.Common\0.9.3\en-US\about_DscResource.Common.help.txt
> * .\NetworkingDsc\Modules\DscResource.Common\0.9.3\DscResource.Common.psm1
> * .\NetworkingDsc\Modules\DscResource.Common\0.9.3\DscResource.Common.psd1






## check out:
### from: .\NetworkingDsc\DSCResources\DSC_DnsServerAddress\DSC_DnsServerAddress.psm1
      ---------------------------------------------------------------------------

                                                 vv  .\NetworkingDsc\DSCResources  vv
                                vv                      .\NetworkingDsc                      vv
               vv                                      .\NetworkingDsc\Modules                                     vv
`$modulePath = Join-Path -Path (Split-Path -Path (Split-Path -Path $PSScriptRoot -Parent) -Parent) -ChildPath 'Modules'  `
              ==>  .\NetworkingDsc\Modules



### Import the Networking Common Module
                                                             vv             NetworkingDSC.Common\NetworkingDsc.Common.psm1             vv
                     vv                       .NetworkingDSC\Modules\NetworkingDSC.Common\Networking.Common.psm1                       vv
`Import-Module -Name (Join-Path -Path $modulePath -ChildPath (Join-Path -Path 'NetworkingDsc.Common' -ChildPath 'NetworkingDsc.Common.psm1')) `
                    ==>  .NetworkingDsc\Modules\NetworkingDsc.Common\NetworkingDsc.Common.psm1



`Import-Module -Name (Join-Path -Path $modulePath -ChildPath 'DscResource.Common')`
                    ==>  .\NetworkingDsc\Modules\DscResource.Common
                    | imports the following module:
                                                   | | |
                                                   V V V                 
                      - Modules\DscResource.Common\0.9.3\DscResource.Common.psd1
                      - Modules\DscResource.Common\0.9.3\DscResource.Common.psm1



### Import Localization Strings
`$script:localizedData = Get-LocalizedData -DefaultUICulture 'en-US'`
                        | imports the following:
                          - Modules\DscResource.Common\0.9.3\en-US\about_DscResource.Common.help.txt
                          - Modules\DscResource.Common\0.9.3\en-US\DscResource.Common.strings.psd1


***




## Common networking folder structure pattern found in some DSC modules:

> ResourceContainerFolder\MoreSpecificResourceFolder\README.MD
> ResourceContainerFolder\MoreSpecificResourceFolder\en-US\MoreSpecificResource.Strings.psd1
> ResourceContainerFolder\MoreSpecificResourceFolder\en-US\about_MoreSpecificResource.help.txt
> ResourceContainerFolder\MoreSpecificResourceFolder\MoreSpecificResource.psm1
> ResourceContainerFolder\MoreSpecificResourceFolder\MoreSpecificResource.data.psd1
                                                     ^ ^ ^ can be used to load required additional data or fields for the module when loaded

                                                           examples:
                                                                `@{`
                                                                    `ParameterList = @(`
                                                                        `@{`
                                                                            `ParameterName = 'AdvertiseDefaultRoute'`
                                                                            `PropertyName = 'AdvertiseDefaultRoute'`
                                                                        `},`
                                                                        `@{`
                                                                            `ParameterName = 'Dhcp'`
                                                                            `PropertyName = 'Dhcp'`
                                                                        `},`
                                                                        `@{`
                                                                            `ParameterName = 'WeakHostSend'`
                                                                            `PropertyName = 'WeakHostSend'`
                                                                        `},`
                                                                        `@{`
                                                                            `ParameterName = 'NlMtuBytes'`
                                                                            `PropertyName = 'NlMtu'`
                                                                        `}`
                                                                    `)`
                                                                `}`

                                                                ----- OR -----

                                                                `@{`
                                                                    `ParameterList = @(`
                                                                        `@{ Name = 'Name';                Variable = 'FirewallRule';                                    Type = 'String'                  }`
                                                                        `@{ Name = 'DisplayName';         Variable = 'FirewallRule';                                    Type = 'String'                  }`
                                                                        `@{ Name = 'Group';               Variable = 'FirewallRule';                                    Type = 'String'                  }`
                                                                        `@{ Name = 'DisplayGroup';        Variable = 'FirewallRule';                                    Type = ''                        }`
                                                                        `@{ Name = 'Enabled';             Variable = 'FirewallRule';                                    Type = 'String'                  }`
                                                                        `@{ Name = 'Action';              Variable = 'FirewallRule';                                    Type = 'String'                  }`
                                                                        `@{ Name = 'Profile';             Variable = 'FirewallRule';                                    Type = 'Array'; Delimiter = ', ' }`
                                                                        `@{ Name = 'RemotePort';          Variable = 'properties';   Property = 'PortFilters';          Type = 'Array'                   }`
                                                                        `@{ Name = 'LocalPort';           Variable = 'properties';   Property = 'PortFilters';          Type = 'Array'                   }`
                                                                        `@{ Name = 'Protocol';            Variable = 'properties';   Property = 'PortFilters';          Type = 'String'                  }`
                                                                        `@{ Name = 'Program';             Variable = 'properties';   Property = 'ApplicationFilters';   Type = 'String'                  }`
                                                                        `@{ Name = 'LocalAddress';        Variable = 'properties';   Property = 'AddressFilters';       Type = 'ArrayIP'                 }`
                                                                        `@{ Name = 'LocalUser';           Variable = 'properties';   Property = 'SecurityFilters';      Type = 'String'                  }`
                                                                        `@{ Name = 'Package';             Variable = 'properties';   Property = 'ApplicationFilters';   Type = 'String'                  }`
                                                                        `@{ Name = 'Platform';            Variable = 'FirewallRule';                                    Type = 'Array'                   }`
                                                                        `@{ Name = 'RemoteAddress';       Variable = 'properties';   Property = 'AddressFilters';       Type = 'ArrayIP'                 }`
                                                                        `@{ Name = 'RemoteMachine';       Variable = 'properties';   Property = 'SecurityFilters';      Type = 'String'                  }`
                                                                        `@{ Name = 'RemoteUser';          Variable = 'properties';   Property = 'SecurityFilters';      Type = 'String'                  }`
                                                                        `@{ Name = 'IcmpType';            Variable = 'properties';   Property = 'PortFilters';          Type = 'Array'                   }`
                                                                        `@{ Name = 'LocalOnlyMapping';    Variable = 'FirewallRule';                                    Type = 'Boolean'                 }`
                                                                        `@{ Name = 'LooseSourceMapping';  Variable = 'FirewallRule';                                    Type = 'Boolean'                 }`
                                                                        `@{ Name = 'OverrideBlockRules';  Variable = 'properties';   Property = 'SecurityFilters';      Type = 'Boolean'                 }`
                                                                        `@{ Name = 'Owner';               Variable = 'FirewallRule';                                    Type = 'String'                  }`
                                                                    `)`
                                                                `}`

                                                    **The above example is called using the following:**
                                                    <# 
                                                        This is an array of all the parameters used by this resource 
                                                        It can be used by several of the functions to reduce the amount of code required 
                                                        Each element contains 3 properties: 
                                                        Name: The parameter name 
                                                        Source: The source where the existing parameter can be pulled from 
                                                        Type: This is the content type of the paramater (it is either array or string or blank) 
                                                        A blank type means it will not be compared 
                                                        data ParameterList 
                                                        Delimiter: Only required for Profile parameter, because Get-NetFirewall rule doesn't 
                                                        return the profile as an array, but a comma delimited string. Setting this value causes 
                                                        the functions to first split the parameter into an array. 
                                                    #>
                                                    `$script:resourceData = Import-LocalizedData ``
                                                        `-BaseDirectory $PSScriptRoot ``
                                                        `-FileName 'DSC_Firewall.data.psd1'`
                                                    `$script:parameterList = $script:resourceData.ParameterList`


## ACTUAL FOLDER STRUCTURE EXAMPLES                                                                
---------------------------------------------------------------------------------
> DSCResources\DSC_Route\README.MD
> DSCResources\DSC_Route\en-US\DSC_Route.strings.psd1
> DSCResources\DSC_Route\en-US\about_Route.help.txt
> DSCResources\DSC_Route\DSC_Route.schema.mof
> DSCResources\DSC_Route\DSC_Route.psm1
---------------------------------------------------------------------------------
> DSCResources\DSC_ProxySettings\README.md
> DSCResources\DSC_ProxySettings\en-US\DSC_ProxySettings.strings.psd1
> DSCResources\DSC_ProxySettings\en-US\about_ProxySettings.help.txt
> DSCResources\DSC_ProxySettings\DSC_ProxySettings.schema.mof
> DSCResources\DSC_ProxySettings\DSC_ProxySettings.psm1
---------------------------------------------------------------------------------
> DSCResources\DSC_NetworkTeamInterface\README.MD
> DSCResources\DSC_NetworkTeamInterface\en-US\DSC_NetworkTeamInterface.strings.psd1
> DSCResources\DSC_NetworkTeamInterface\en-US\about_NetworkTeamInterface.help.txt
> DSCResources\DSC_NetworkTeamInterface\DSC_NetworkTeamInterface.schema.mof
> DSCResources\DSC_NetworkTeamInterface\DSC_NetworkTeamInterface.psm1
---------------------------------------------------------------------------------
> DSCResources\DSC_NetworkTeam\README.MD
> DSCResources\DSC_NetworkTeam\en-US\DSC_NetworkTeam.strings.psd1
> DSCResources\DSC_NetworkTeam\en-US\about_NetworkTeam.help.txt
> DSCResources\DSC_NetworkTeam\DSC_NetworkTeam.schema.mof
> DSCResources\DSC_NetworkTeam\DSC_NetworkTeam.psm1
---------------------------------------------------------------------------------