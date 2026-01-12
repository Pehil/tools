# tools

## Fonts 
- PkgTTC-SGr-IosevkaTerm

## Disable `.DS_Store` file creation
```bash
defaults write com.apple.desktopservices DSDontWriteNetworkStores -bool TRUE
defaults write com.apple.desktopservices DSDontWriteUSBStores -bool TRUE
defaults write com.apple.desktopservices DSDontWriteToDiskStores -bool TRUE
killall Finder
```

- How reset it
```bash
defaults delete com.apple.desktopservices DSDontWriteNetworkStores
defaults delete com.apple.desktopservices DSDontWriteUSBStores
defaults delete com.apple.desktopservices DSDontWriteToDiskStores
killall Finder
