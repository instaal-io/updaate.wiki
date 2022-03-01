## Theme Features

## Customization

### Basic

``` java

        new updaate(this)
                .setTheme(updaate.SIMPLE_THEME)
                .check());

```

### Customizations

```java

        new updaate(this)
                .setTheme(updaate.SIMPLE_THEME)
                .setAppIcon(R.mipmap.ic_launcher)
                .setTitle("An Update Available")
                .setPositiveLabel("Update Now")
                .setNegativeLabel("Maybe Later")
                .setBackgroundColor(Color.parseColor("#FFFFFF"))
                .setNegativeButtonColor(Color.parseColor("#dddddd"))
                .setPrimaryColor(R.color.colorPrimary)
                .setSecondaryColor(Color.parseColor("#666666"))
                .setPositiveTextColor(Color.WHITE)
                .shouldCheckAfterLaunch(1)
                .setCancelable(true)
                .check());
```


## Attributes

| Keyword | Type | Values | Description | 
|---------|------|--------|-------------|
| `setTheme` | String | SIMPLE, DEFAULT, ADVANCED | Select From Prebuilt Theme |
| `setAppIcon` | Drawable | R.drawable, R.mipmap | Dialog Top Icon |
| `setTitle` | String | Any Text | Dialog Title |
| `setPositiveLabel` | String | Any Text | Positive Button Text |
| `setNegativeLabel` | String | Any Text | Negative Button Text |
| `setBackgroundColor` | Int | R.color, Color.Name, Color.parse | Dialog Background Color | 
| `setPrimaryColor` | Int | R.color, Color.Name, Color.parse | Color for Primary Objects |
| `setSecondaryColor` | Int | R.color, Color.Name, Color.parse | Color for Secondary Objects | 
| `setPositiveTextColor` | Int | R.color, Color.Name, Color.parse | Color for Positive Button Text |
| `setNegativeButtonColor` | Int |  R.color, Color.Name, Color.parse | Negative Button Background Color | 
| `setCancelable` | boolean | true, false | Cancelable if touched outside of dialog |
| `shouldCheckAfterLaunch` | Int | Integer | Again Check for Update on (N)th Launch | 
| `check` |  | | Start Checking for update | 



## Examples
Here are some examples of how much customizations can be done with the SIMPLE theme.

| 1 | 2 | 3 |
|---------|--------|----------|
| ![1](https://github.com/instaal-io/updaate/blob/master/files/wiki_files/simple/Screenshot_1.png) | ![2](https://github.com/instaal-io/updaate/blob/master/files/wiki_files/simple/Screenshot_2.png) | ![3](https://github.com/instaal-io/updaate/blob/master/files/wiki_files/simple/Screenshot_3.png) |





