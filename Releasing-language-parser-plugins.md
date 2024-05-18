Additional language parser plugins (in the `/plugins` folder) are released to pypi independently of Lute.

For example:

```
pushd plugins/lute-mandarin/
flit publish --repository pypi
popd
```

After releasing, do the regular [release wrap-up](./Releases#publicize-and-wrap-up).