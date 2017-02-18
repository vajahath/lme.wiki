## You can add your own color scheme to your project and make it unique!
It's simple. Here's how:

 1. Go to your application root directory
 2. Create an `lmeconfig.json` file there with the following content.
 3. Restart your application.

### Content of `lmeconfig.json`
Basically, this file describes your configurations that the `lme` should follow. If no such valid files are found at the application root, it will follow the default configurations.

Below is an example `lmeconfig.json`:
```json
{
	"colors": {
		"logs": {
			"default": ["red"],
			"error": ["bgRed", "cyan"]
		}
	}
}
```
This configuration will overwrite the default configurations.
So,

 - when you use `lme.d("hi")` next time, it will be in **red**.
 - when you use `lme.e("hi")` next time, text-color will be **cyan** and background-color will be **red**.
 - the changes will also be reflected in corresponding line functions. In this case, `lme.line()`,  `lme.dline()`, `lme.eline()`.
 - Nothing else will be changed.

### Possible values in `lmeconfig.json`

#### Styling
| Available colors   | Background colors    | Modifiers                               |
| :----------------- | :------------------- | :-------------------------------------- |
| `black`            | `bgBlack`            | `reset`                                 |
| `red`              | `bgRed`              | `bold`                                  |
| `green`            | `bgGreen`            | `dim`                                   |
| `yellow`           | `bgYellow`           | `italic` (not widely supported)         |
| `blue`             | `bgMagenta`          | `underline`                             |
| `magenta`          | `bgCyan`             | `inverse`                               |
| `cyan`             | `bgWhite`            | `hidden`                                |
| `white`            | `bgBlue`             |`strikethrough` (not widely supported)   |
| `gray`             |

You can specify multiple styles for a text by mentioning it as an `Array`.
Example:

```json
{
	"colors": {
		"logs": {
			"error": ["bgRed", "cyan", "bold"]
		}
	}
}
```

#### Properties and its jobs
Below is the list of all properties and its jobs that the `lmeconfig.json` file can have.

| Properties               | what it does?    |
| :----------------------- | :--------------- |
| `colors.logs.default`    | styles `lme.d()` |
| `colors.logs.success`    | styles `lme.s()` |
| `colors.logs.error`      | styles `lme.e()` |
| `colors.logs.warning`    | styles `lme.w()` |
| `colors.logs.highlight`  | styles `lme.h()` |
| `colors.logs.info`       | styles `lme.i()` |
| `colors.logs.trace`      | styles `lme.t()` |

### Default configurations
You can find default configurations in
```bash
./node_modules/lme/lmeDefaultConfig.json
```
> **Note:** It is not recommended to alter this file. If you need to change it, adding an `lmeconfig.json` file at the application root directory is equivalent and safe.

here is an example:
```json
{
	"colors": {
		"logs": {
			"default": ["white"],
			"success": ["bold", "green"],
			"warning": ["bgYellow", "black"],
			"error": ["bgRed", "white"],
			"highlight": ["bgCyan", "black"],
			"info": ["bold", "cyan"],
			"trace": ["green"]
		}
	}
}

```