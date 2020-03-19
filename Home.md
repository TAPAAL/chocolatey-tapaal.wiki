Get hash:
Get-FileHash  .\tapaal-X.X.X-win64.zip

Test Package
  `choco install tapaal -dv -s .`

Push package
  `choco push tapaal.*.nupkg`