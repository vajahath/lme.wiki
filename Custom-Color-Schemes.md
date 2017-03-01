![](https://raw.githubusercontent.com/vajahath/lme/master/media/banner.jpg)

## You can add your own color scheme to your project and make it unique! Oh yes!
It's simple. Here's how:

 1. Go to your application root directory
 2. Create an `lmeconfig.json` file there with the following content.
 3. Restart your application.

## Content of `lmeconfig.json`
Basically, this file describes your configurations that the `lme` should follow. If no such valid files are found at the application root, it will follow the default configurations.

Below are examples for `lmeconfig.json` files:

#### Changing Text Color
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

#### Changing Line Color
```json
{
	"colors":{
		"lines": {
			"default": ["bgWhite", "blue"],
			"success": ["bold", "red"],
		}
	}
}

```
[combined view](#default-configurations)

These configurations will overwrite the default configurations.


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
| `colors.lines.default`    | styles `lme.dline()` |
| `colors.lines.success`    | styles `lme.sline()` |
| `colors.lines.error`      | styles `lme.eline()` |
| `colors.lines.warning`    | styles `lme.wline()` |
| `colors.lines.highlight`  | styles `lme.hline()` |
| `colors.lines.info`       | styles `lme.iline()` |
| `colors.lines.trace`      | styles `lme.tline()` |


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
		},
    "lines": {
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