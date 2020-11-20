# Documentation

- [Commands Documentation](https://github.com/Throvn/terminal-emulator/wiki/Docs:-Commands)
- Filesystem Documentation
- Path Documentation

## Add new file
1. create a new `filename.ts` in `src/`
2. in `webpack.config.js` add `'./src/filename.ts'` to the entry array
3. Paste this into `filename.ts`. Use the following snippet so you have access to all of the important functions and variables:
```typescript
import {Helper} from './core'
import {Commands, fs, domCmd} from './init'

/* Start your new project here */
```

## Additional Stuff

### This project is far from done!
- If you have noticed an issue or bug report it [here.](https://github.com/Throvn/terminal-emulator/issues)
- Contributors and maintainers always welcome!
- If you have used this project for your project, let me know :)
- Share your contributions so others can profit too.

### TODOs & some ideas (for now)

1. [x] clean up the code
2. [ ] rewrite the autocomplete method for the sake of performance
3. [x] split the code into multiple files
4. [x] fully document the code
5. [ ] add the ability to create files via `echo` or `nano` command
    - [ ] save files created by the user in local storage.
7. [x] use webpack
8. [x] fix the last commands issue (Arrow Up should always work)