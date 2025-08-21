# flutter_release_guide

A new Flutter project.

## Getting Started

Here we have to  learn about the app release guide 

Release build commands (pick what you need):
Android App Bundle (for Play):

flutter build appbundle --release \
  --obfuscate --split-debug-info=build/symbols

(Obfuscation + split debug info keeps your bundle smaller and gives you symbol maps for stack traces. Store the build/symbols folder someplace safe.)

iOS build (from macOS):
flutter build ipa --release
