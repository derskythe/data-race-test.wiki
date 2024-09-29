## Buildbot location

We have a continuous build of **ThreadSanitizer** where the fresh binaries are built regularly.<br />
Please make sure the bots are green for the given revision when downloading a `TSan` binary.<br />

## Downloading `TSan` binaries

You may download the latest **ThreadSanitizer** binaries at http://build.chromium.org/p/client.tsan/binaries.

### For Linux and Mac

> [!CAUTION]
>
> I didn't find a correct URL<br />
> 
> Please see a latest tutorial how to [build from sources](https://github.com/google/sanitizers/wiki/ThreadSanitizerDevelopment)
> 


For example, to get the [4356](https://code.google.com/p/data-race-test/source/detail?r=4356) build<br />
for x86_64 Linux you will need to do:

```bash
wget http://build.chromium.org/p/client.tsan/binaries/tsan-r4356-amd64-linux-self-contained.sh
chmod +x tsan-r4356-amd64-linux-self-contained.sh
```

### For Windows

For Windows, we store the binaries as self-extracting [7z](http://www.7-zip.org/) archives<br />
For example, to get the [4356](https://code.google.com/p/data-race-test/source/detail?r=4356) package, please download and run
[tsan-r4356-x86-windows-sfx.exe](http://build.chromium.org/p/client.tsan/binaries/tsan-r4356-x86-windows-sfx.exe)<br />
This will extract the binaries into a `tsan-x86-windows` subdirectory, `tsan.bat` is what you want.

> [!CAUTION]
>
> This link is also not working<br />
> 
> Please see a latest tutorial how to [build from sources](https://github.com/google/sanitizers/wiki/ThreadSanitizerDevelopment)
> 

### Regarding Licensing on Windows

**ThreadSanitizer** itself is published under [GPLv2](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html).<br />
The binaries for Windows depend on third party software,<br />

[See for the details](https://raw.githubusercontent.com/derskythe/data-race-test/refs/heads/master/tsan/license_for_windows.txt).
