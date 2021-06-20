Get info
```
% brew search java
% brew info java
% brew info java11

% brew search openjdk
% brew search openjdk@11
```

Installation
```
% brew install openjdk@16
% brew reinstall openjdk
```

Installed Directory
```
/usr/local/Cellar/openjdk/16.0.1
```

Create a symbolic link (symlink) so that the macOS java wrapper can find it.
```
% sudo ln -sfn /usr/local/opt/openjdk/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk.jdk
% sudo ln -sfn /usr/local/opt/openjdk@11/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-11.jdk
```

Check the installed Java
```
% /usr/libexec/java_home -V
% ls -lsah /Library/Java/JavaVirtualMachines/

```


Update `.zshrc`

```
JAVA_HOME=$(/usr/libexec/java_home -v16)
PATH="${JAVA_HOME}/bin:${PATH}"
export PATH
```

Check current version
```
% source ~/.zshrc                         
% java -version
```

Optional
```
% echo 'export PATH="/usr/local/opt/openjdk/bin:$PATH"' >> ~/.zshrc
% echo 'export PATH="/usr/local/opt/openjdk@8/bin:$PATH"' >> ~/.zshrc  
```

## References

1. https://openjdk.java.net/
1. https://mkyong.com/java/how-to-install-java-on-mac-osx/