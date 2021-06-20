Update `.zshrc`

```
JAVA_HOME=$(/usr/libexec/java_home -v16)
PATH="${JAVA_HOME}/bin:${PATH}"
export PATH
```

Check current version
```
~ % source ~/.zshrc                         
~ % java -version
```

## References

1. https://mkyong.com/java/how-to-install-java-on-mac-osx/