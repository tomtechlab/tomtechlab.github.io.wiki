```ruby
require 'redcarpet'
markdown = Redcarpet.new("Hello World!")
puts markdown.to_html
```

```powershell
#input-from-commandline #instanceid #command
param(
     [Parameter(Mandatory=$false)]
     [string]$ec2id,
	 [Parameter(Mandatory=$false)]
     [string]$command
	 )

#import-modules
$psmodule = "AWSPowershell"
Import-Module -name $psmodule
```
