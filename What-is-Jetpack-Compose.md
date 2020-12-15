# What is Jetpack Compose

Jetpack Compose ဆိုတာ Android အတွက်နောက်ဆုံးပေါ် UI Framework ပါ ။ XML နဲ့ UI တွေရေးခဲ့ရတာတွေကို Jetpack Compose ကို သုံးပြီး ရေးလို့ရလာပါမယ် ။

Jetpack Compose နဲ့ ရေးတဲ့ Image နဲ့ TextView တစ်ခုပါတဲ့ Layout က ဒီလိုပါ ။

``` kotlin
@Composable
fun ImageAndText(){
  Row {
    Image(imageResource(R.drawable.icon))
    Text("Hello")
  }
}
```

အဲ့ Layout ကို Activity မှာထည့်ရင် ဒီလိုဖြစ်သွားပါတယ် ။

``` kotlin
class SampleActivity : AppCompatActivity {
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
          ImageAndText()
        }
    }    
}
```

***

## Imperative နဲ့ Declarative

Jetpack Compose ဟာ Declarative Style နဲ့ ရေးရတဲ့ UI Framework ပါ ။ React, SwiftUI, Flutter တို့လည်း Declarative UI Framework တွေဖြစ်တဲ့အတွက် သူတို့နဲ့ ရေးရတဲ့ ပုံစံကအစ ခပ်ဆင်ဆင်ရှိပါတယ် ။ Jetpack Compose ရဲ့ Lead Developer က React background က လာတဲ့သူဖြစ်ပါတယ် ။

အရင်က XML တွေကို သုံးခဲ့တုန်းက ရေးရတယ် Style ဟာ Imparative Style လို့ခေါ်တယ် ။ Jetpack Compose ရဲ့ Declarative Style နဲ့ ဘာကွာလဲဆိုတာကို အောက်ကရှင်းပြချက်လေးမှာကြည့်ရင်မြင်သာမယ်လို့ထင်ပါတယ် ။ [ ဒီနမူနာကို Leland Richardson‎ က Android Summit 2019 မှာ ရှင်းပြသွားခဲ့တာပါ ။](https://youtu.be/Q9MtlmmN4Q0?t=524)

### UI Logic
<img src="https://raw.githubusercontent.com/hashlin/compose-mm/master/images/imperative_vs_declarative_sample.png" width="600">

Logic က ဒီလိုရှိမယ် ။
* စာအကုန်ဖတ်ထားပြီးသားဆို စာအိတ်အပိတ်လေးပဲပြမယ် ။
* မဖတ်ရသေးတဲ့စာရှိရင် စာအိတ်ဖွင့်နေတာလေးကိုပြမယ် ။ Count ကိုပြမယ် ။
* မဖတ်ရသေးတာက 99 ထက်ကျော်နေရင် မီးတောက်လေးပါပြမယ် ။  
  
### Imperative Style နဲ့ဆိုရင် 
<img src="https://raw.githubusercontent.com/hashlin/compose-mm/master/images/imperative_sample.png" width="600">

Imperative Style ( XML ) နဲ့ ရေးတဲ့အခါ UI ကို တည်ဆောက်တဲ့ဟာက တစ်နေရာ ၊ ကိုယ်လိုချင်တဲ့ Data ရတဲ့အခါ UI ကို ဘယ်လိုပုံစံ Update လုပ်ပါဆိုတာက တစ်နေရာပါ ။ အဲ့အခါကျတော့ အပေါ်က Code လိုမျိုးရေးရမယ် ။ မီးတောက်ကို နှစ်ကြိမ်ထည့်မပြမိစေဖို့ အရင်က ထည့်ထားပြီးပြီလားဆိုတာမျိုး စစ်ဖို့ပါလိုသေးတာပေါ့ ။



### Declarative Style နဲ့ဆိုရင်
<img src="https://raw.githubusercontent.com/hashlin/compose-mm/master/images/declarative_sample.png" width="600">

Declarative Style ရေးတဲ့ အခါ UI Code ကို Logic Flow နဲ့ တစ်သားတည်းထည့်ရေးလို့ရတယ် ။ ပိုရှင်းအောင်ပြောရရင် UI တည်ဆောက်တဲ့နေရာနဲ့ Data ကို ဘယ်လိုပြချင်တာလဲဆိုတာက ရောပြီးရေးရတဲ့အတွက် တစ်စုတစ်စည်းတည်းဖြစ်နေတော့ ဘယ်လို UI ပေါ်ချင်တာလဲဆိုတာ မြင်သာတာပေါ့ ။
