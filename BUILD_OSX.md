BitShares OS X Build Instructions
===============================

1. Install XCode and its command line tools by following the instructions here: https://guide.macports.org/#installing.xcode. 
   In OS X 10.11 (El Capitan) and newer, you will be prompted to install developer tools when running a devloper command in the terminal. This step may not be needed.

2. Install Homebrew by following the instructions here: http://brew.sh/

3. Initialize Homebrew:
   ```
   brew doctor
   brew update
   ```

4. Install dependencies:
   ```
   brew install boost@1.60 cmake git openssl autoconf automake 
   brew link --force openssl 
   brew link --force boost@1.60
   ```

5. Clone the GRE-Core repository:
   ```
   git clone https://github.com/gre-foundation/gre-core.git
   cd gre-core
   ```

8. Build GRE-Core:
   ```
   git submodule update --init --recursive
   cmake .
   make
   ```