The Linode Manager uses [npm shrinkwrap](https://docs.npmjs.com/cli/shrinkwrap) to lock down dependency versions.

When installing a new dependency, including the `--save` flag will automatically update the `shrinkwrap.json` file.

```
npm install packagename --save
```

If you run into issues, for example if you have already added a dependency to `package.json` manually, remove the dependency from `package.json` and from `node_modules`, then take the step listed above.
