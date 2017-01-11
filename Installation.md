### 使用pod安装
1.在podfile中添加pod 'LWCalendar'

2.在需要使用的地方添加``
```objc
#import "LWCalendarHeader.h" 
```
3.实现代理LWDatePickerDelegate
```objc
@interface ViewController ()< LWDatePickerDelegate >

@end 

-(void)onDateSet:(LWDatePickerDialog *)dialog StartDate:(NSDate *)start EndDate:(NSDate *)end{
NSLog(@"onDateSet");
}

``` 
4.创建和显示

```objc
[[LWDatePickerDialog initWithDate:[NSDate date] Delegate:self] show]; 
```
### 使用源码
1.下载源码，将LWCalendar文件夹加入自己的工程

2.在需要使用的地方添加

```objc
	#import "LWCalendarHeader.h" 
```
3.实现代理LWDatePickerDelegate
```objc
    @interface ViewController ()< LWDatePickerDelegate >

    @end 

    -(void)onDateSet:(LWDatePickerDialog *)dialog StartDate:(NSDate *)start EndDate:(NSDate *)end{
        NSLog(@"onDateSet");
    }

```
4.创建和显示
```objc
    [[LWDatePickerDialog initWithDate:[NSDate date] Delegate:self] show]; 
```