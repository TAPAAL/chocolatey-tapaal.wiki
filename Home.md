Get hash:
Get-FileHash  .\tapaal-X.X.X-win64.zip

Build package
  `choco pack `

Test Package
  `choco install tapaal -dv -s .`

Push package
  `choco push tapaal.*.nupkg`