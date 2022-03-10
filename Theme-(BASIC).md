## Theme Features
A simple material design theme. It has customizations but is limited in numbers. 

## Usage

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

## Customizations


- `.setTheme()`	- For selecting Theme. If not set then it'll choose the DEFAULT Theme.
- `.setTitle()` -  For Changing the Title.
- `.setAppIcon()` - For Changing the App Icon.
- `.setPositiveLabel()` - For Changing the Positive Button Text.
- `.setNegativeLabel()` - For Changing the Negative Button Text.
- `.setBackgroundColor()` -  For Changing the Background Color.
- `.setPrimaryColor()` -  For Changing the Primary Color (Color of Title, Latest Version and Positive Button Background).
- `.setSecondaryColor()` -  For Changing the Secondary Color (Color of Your Version, Negative Button Text).
- `.setPositiveTextColor()` -  For Changing the Positive Text Color.
- `.setNegativeButtonColor()` - For Changing the Negative Button Color.
- `.shouldCheckAfterLaunch()` -  After how many launch, the library will recheck for update. If not set it will check in every launch.
- `.setCancelable()` -  For Setting the dialog to be cancelable if touch outside the dialog.
- `.check()` - Start Checking. IT MUST BE CALLED.


## Attributes

| Keyword | Type | Values | Description | 
|---------|------|--------|-------------|
| `setTheme` | String | SIMPLE | Select From Prebuilt Theme |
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





