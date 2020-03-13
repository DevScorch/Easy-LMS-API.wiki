## Spectre-2

The Spectre-2 API is a API written as a LMS. It was initially written for a cooking website. But after the client pulled out of the project we decided to use it as a system for our own website named Devscorch. 

## Vapor-Swift

The Api itself is completely written in Swift. Apples programming languages for their ecosystem. This with the Help of thee Vapor framework. The API is fast, reliable and a low resource user because of the use of the Swift programing language. 

## How to run Spectre-2

First we will start with installing Swift. In this case I take Ubuntu as a example.

1. Update your ubuntu system
> sudo apt-get update

2. Install some Swift prerequisites and python 2.7
> sudo apt-get install clang libicu-dev libpython2.7

3. Install the latest swift compiler

> wget https://swift.org/builds/swift-5.0-release/ubuntu1604/swift-5.0-RELEASE/swift-5.0-RELEASE-ubuntu18.04.tar.gz

4. Add Swift to the Toolchain so you can use Swift system wide
> export PATH=swift-5.0-RELEASE-ubuntu18.04/usr/bin:"${PATH}"

5. Add Swift to the bashrc
> export PATH=swift-5.0-RELEASE-ubuntu18.04/usr/bin:"${PATH}"

## Installing the Vapor Framework

1. Download the Vapor framework
> curl -sL apt.vapor.sh -o apt.vapor.sh

2. Execute the script
> bash ./apt.vapor.sh

3. Install Vapor
> sudo apt-get install vapor

4. Verify if Vapor is installed right
> curl -sL check.vapor.sh -o check.vapor.sh
> bash ./check.vapor.sh

Now Vapor is completely installed. 