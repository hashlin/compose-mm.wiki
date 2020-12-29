## Android Views
Android app တွေမှာ Screen ပေါ်မှာ မြင်နေရ UI အစိတ်အပိုင်းတွေက View ကို extends လုပ်ထားတဲ့ Class တွေပါ ။

``` java
class Button extends TextView {
    ...
}

class TextView extends View {
    ...
}
```

``` java
class ViewGroup extends View {
    ...
}
```

Android ရဲ့ View Class ကို  [ဒီမှာကြည့်လို့ရပါတယ် ](https://android.googlesource.com/platform/frameworks/base/+/a175a5b/core/java/android/view/View.java)။ Line ပေါင်း ၁၅၀၀၀ ကျော်ရှိပါတယ် ။
သူ့ဆီမှာက Android View နဲ့ ပတ်သက်တဲ့ Logic တွေ အကုန်ပါတယ် ။ ဒီ View က Android စပေါ်ကတည်းကရှိခဲ့တာပါ ။ နှစ်ပေါင်း ၁၀ ကျော်လည်းကြာခဲ့ပြီ ။ Android ရဲ့ Tech Stack တွေကိုကလည်း အပြောင်းအလဲတွေများလာတယ် ။ အယူအဆတွေကလည်း ပြောင်းလဲလာတယ် ။ အဲဒီထဲမှာမှ Jetpack Compose ပေါ်လာဖို့ တွန်းအားဖြစ်စေတဲ့ လက်ရှိ View တွေတည်ဆောက်ပုံတွေရဲ့ အားနည်းချက်တချို့ကို သိထားသင့်ပါတယ် ။

## ဘယ် View ကို extends လုပ်မလဲ 
ပထမဆုံးတွေ့ရတဲ့ ပြဿနာတစ်ခုက CustomView တစ်ခုဆောက်မယ်ဆိုရင် ဘယ် View ကို extends လုပ်သင့်တာလဲဆိုတာရွေးဖို့ခက်တာ ။ နမူနာပြရရင် Button လိုပေါ့ ။ 

Button က TextView ကို extends လုပ်ထားတယ် ။ Button က စာသားပဲပါတဲ့ Button ဆိုရင်တော့ TextView ကို extends လုပ်ထားတာ မှန်သယောင်ရှိပေမယ့် Icon ရယ် ၊ စာသားရယ် ပါတဲ့ Button ဆိုရင် TextView ကို extends လုပ်ထားတာကသိပ်ပြီး သဘာဝမကျတော့ဘူး ။

Button ကို နှိပ်လိုက်ရင် Button အပေါ်မှာ Progress လေးပါပြချင်တယ် ထားပါတော့ ။ Button Class ထဲမှာပဲ Progress ပြတဲ့ Function တွေထည့်မှာလား ။ Button ကို extends လုပ်ပြီး `LoadingButton` ဆိုတာမျိုး ဖန်တီးမလား ။ View ကိုပဲ တိုက်ရိုက် extends လုပ်လိုက်မလား ။ အစရှိသဖြင့် ဆုံးဖြတ်ရခက်လာရော ။


Jetpack Compose မှာကျတော့ UI Component (View) အားလုံးက Function တွေပါပဲ ။ Extends လုပ်လို့မရတော့ဘူး ။ လုပ်ဖို့လည်းမလိုတော့ဘူး ။ အောက်ကနမူနာကို ကြည့်လိုက်ရင်သဘောပေါက်လွယ်သွားမယ်ထင်ပါတယ် ။ 

``` kotlin
// It is just a sample to explain concept. Actual implementation will be a bit different.
@Composable
fun LoadingButtion() {
  Row {
    ProgressIndicator()
    Button()
  }
}
```



## State ကို ဘယ်လိုသိမ်းမလဲ ။
Android ရဲ့ View Class တွေမှာ State ကို သိမ်းထားတာမျိုးရှိပါတယ် ။ ဥပမာ CheckBox လိုပေါ့ ။

CheckBox တစ်ခုက checked လုပ်ထားတယ် မထားဘူးဆိုတာကို CheckBox Class ထဲမှာ variable နဲ့ သိမ်းထားတာရှိပါတယ် ။

``` kotlin
checkBox.isChecked
```

CheckBox ကို အမှန်ခြစ်တာ ၊ ဖြုတ်တာကို သိချင်ရင် `checkBox.setCheckChangedListener` သို့မဟုတ် `checkBox.setOnClickListener` ဆိုတာမျိုးကို သုံးပြီး သက်ဆိုင်ရာ Activity တို့က နားထောင်ရတယ် ။ ရလာတဲ့တန်ဖိုးကို Business Logic အတွက် variable တစ်ခုနဲ့သိမ်းထားတာမျိုးလုပ်ရတာပေါ့ ။ 

အဲ့နေရာမှာ ပြဿနာတစ်ခုရှိတာက **Single Source of Truth** မရှိတော့တာပါ ။ View ရဲ့ အထဲမှာ state ကို သိမ်းထားသလို state ပြောင်းတာကိုသိဖို့ Listener တွေထည့်နေရတာကိုး ။

CheckBox ကို programmatically အမှန်ခြစ်ချင်ရင်လည်း `checkBox.isChecked = true` ဆိုတာကိုသုံးပြီး CheckBox ထဲက state ကို သွားပြီး Update လုပ်ပေးရပါတယ် ။


Jetpack Compose မှာကျတော့ State ကို View ကိုယ်တိုင်ကရော Application Logic ကရော နှစ်နေရာထိန်းနေရတာမျိုးမဖြစ်အောင် လုပ်ပေးထားတယ် ။  Jetpack Compose ရဲ့ CheckBox ရဲ့ Code ကို ကြည့်လိုက်ရင်နားလည်ရပိုလွယ်သွားမယ် ။ အောက်မှာနမူနာပြထားတာက နားလည်ရလွယ်အောင်ပြထားတာပါ ။ တကယ့် implementation ကို [ဒီမှာကြည့်လို့ရပါတယ်](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-master-dev:compose/material/material/src/commonMain/kotlin/androidx/compose/material/Checkbox.kt;l=83?q=Checkbox%20compose) ။

``` kotlin
// Function parameters are simplified to be easier to understand
@Composable
fun Checkbox(
    checked: Boolean,
    onCheckedChange: (Boolean) -> Unit
) {

  // Checkbox's logics here

}
```

Jetpack Compose လိုမျိုး Declarative UI Framework တွေမှာ အသုံးများတဲ့ Concept တစ်ခုက **Data In, Event Out** ပါ ။ Data ( State ) တွေကို UI Component တွေမှာ သိမ်းထားတာမျိုး မဟုတ်ပဲ Data တွေက function ထဲကို parameter အနေနဲ့လာတယ် ။ အလားတူပဲ Data ( State ) တွေက အပြောင်းအလဲဖြစ်ရင်လည်း အပြင်ကို Callback တစ်ခုအနေနဲ့ ပြန်ထုတ်ပေးတယ် ။ ဒီ Checkbox ကို အသုံးပြုရင် အောက်ကနမူနာလိုဖြစ်သွားမယ် ။

``` kotlin
@Composable
fun SampleCheckboxUI() {

  // Details about Compose's state will be explained later. "checkState" is pretty similar to LiveData but for Compose.
  val checkState = remember { mutableStateOf<Boolean>(true) }

  Checkbox(checked = checkState.value, onCheckedChange = { checkState.value = it } )

}
```

CheckBox ရဲ့ Data (State) တွေကို အပြင်မှာပဲ `checkState` သိမ်းလိုက်တယ် ။ Single Source of Truth လည်းဖြစ်သွားတယ် ။ Data ကို လိုချင်ရင် `checkState.value` ဆိုတာနဲ့ ပြန်ခေါ်လို့လည်းရတယ် ။


## Coupling vs Cohesion 


Android ရဲ့ အခုလက်ရှိ Layout System က Coupling တွေများတယ် ။
Layout ဆောက်ပြီဆိုရင် 

1. XML ဖိုင်ရှိရမယ်
2. သူနဲ့ ချိတ်ဆက်ထားတဲ့ Activity သို့ Fragment သို့ View တစ်ခုရှိရမယ်
3. XML ထဲက ID နဲ့ Activity ထဲက ID နဲ့ ချိတ်ဆက်ရမယ် ။ အဲဒီနေရာမှာ Coupling က အများဆုံးပဲ ။ XML ထဲမှာ View တစ်ခုရှိတိုင်း Activity ထဲနဲ့ ချိတ်ဆက်မှုတစ်ခုရှိနေတယ် ။

XML ထဲမှာ View တစ်ခုရဲ့ ID ကို ပြောင်းရင် Activity မှာပါလိုက်ပြောင်းဖို့လိုသွားတယ် ။ View ၂၀ လောက်ရှိတယ်ဆိုရင် coupling ကတော်တော်မြှင့်သွားရောပေါ့ ။ 
ပြီးတော့ အပေါ်က ပြောခဲ့သလို View တွေက သူတို့ အထဲမှာပဲ သိမ်းထားတဲ့ State တွေရှိတယ် ။ ဒါကလည်း View နဲ့ Activity ကြားက နောက်ထပ် Coupling တစ်ခုပဲပေါ့ ။

Coupling အကြောင်းပြောရင် Cohesion နဲ့ ယှဥ်ပြီးပြောကြတယ် ။ မတူညီတဲ့ Class (သို့) Scope နှစ်ခုကြားက ချိတ်ဆက်မှုတွေကို Coupling လို့ပြောရင် ၊ Class (သို့) Scope တစ်ခုထဲမှာပဲ သက်ဆိုင်ရာလုပ်ငန်းဆောင်တာတွေက ချိတ်ဆက်နေမှု Cohesion လို့ပြောလို့ရတယ် ။

Coupling ကို လျော့ချပြီး Cohesion ကို တိုးလာစေခြင်းအားဖြင့် UI တွေက ပိုပြီး လွတ်လွတ်လပ်လပ်ရှိလာပါတယ် ။ ( တကယ်က UI မှာမှမဟုတ်ပဲဘူး ၊ Coupling ကိုလျော့ပြီး Cohesion ကို တိုးစေတာက ဆော့ဖ်ဝဲဒီဇိုင်းကောင်းတစ်ခုမှရှိသင့်တဲ့ အလေ့အကျင့်ပါပဲ ။ )

Jetpack Compose မှာတော့ XML နဲ့ Kotlin ( or Java ) code နဲ့ ချိတ်ဆက်သုံးဖို့မလိုတော့ဘူး ။ Compose UI Component တွေက function တွေပဲဆိုတော့ အရင်လို Coupling တွေ မရှိတော့ဘူး ။ ID ကို ဘာပေးထားလဲဆိုတာ ပြန်ကြည့်ရတာမျိုးမရှိတော့ဘူးပေါ့ ။  

ပိုပြီးရှင်းအောင်ပြောရရင် `f(x) = UI` လို့ မှတ်ယူလို့ရတယ် ။ ကိုယ်ပေါ်ချင်တဲ့ UI Component လေးတစ်ခုပေါ်ဖို့ Function တစ်ခုခေါ်ပေးရုံပဲ ။

<img src="https://developer.android.com/images/jetpack/compose/mmodel-simple.png" width="600">

Hello World ဆိုတဲ့ စာသားကိုပေါ်ချင်ရင် `Text("Hello World")` လို့ခေါ်ပေးရုံပဲ ။ အဲဒီတော့ Activity, Fragment နဲ့ UI Component နှစ်ခုကြားကချိတ်ဆက်မှုက ပေါ်ချင်တဲ့စာသားကို parameter pass လုပ်ပေးတာကလွဲလို့ ကျန်တာလုံးဝမရှိတော့ဘူးပေါ့ ။
***

> တကယ်တော့ Jetpack Compose က နောက်ကွယ်မှာ View ကိုပဲသုံးထားတာပါ ။ ရေးလိုက်တဲ့ Jetpack Compose's Composable function တွေက [AndroidComposeView](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-master-dev:compose/ui/ui/src/androidMain/kotlin/androidx/compose/ui/platform/AndroidComposeView.kt?q=AndroidComposeView) ဆိုတဲ့ View ပေါ်မှာ သွားပြီးပြပေးတာပါ ။ ပိုရှင်းအောင်ပြောရရင် Jetpack Compose က Legacy View Architecture တစ်ခုလုံးကို ပြန်ရေးတာမဟုတ်ပါဘူး ။ နောက်ကွယ်မှာသုံးထားတဲ့ View ရဲ့ ရှုပ်ထွေးမှုတွေကို သိစရာမလိုတော့အောင် ၊ Developer တွေအတွက် ပိုပြီးအသုံးပြုရလွယ်အောင် ဖန်တီးပေးလိုက်တာပါ ။
