
![[Pasted image 20240222103952.png]]
[Time is personal. Your year changes when your life changes. | Derek Sivers](https://sive.rs/mny)


>[!multi-column]
>>
>> ## 🧭 Study
>> [[学习方法]] [[GTD]] 	[[外语]]
>> 
>> [[_ MOC - Books|📗BOOK]]
>> [[心智模型 TOC|🧠心智模型]]
>> [[一句话的玩味]]
>> [[一张有趣的图]]
>> [[反直觉]]
>> [[写点儿啥]]
>> [[写作]]
>> [[OB插件]]
>> [[AI]]
>
>> ## ⛏️ Work
>> 🧰 [[工具箱]]
>> [[SQL Server TOC]]
>> [[sqlite MOC]]
>> [[Git MOC]] 
>> [[PowerBuilder MOC]]
>> [[Vue]]
>> 
>
>> ## 😎 Life OS
>> [[基本Q]] [[NotToDo]] [[养生之道]]
>> [[愿望清单]]
>> [[001 @MOC中医|中医]]
>> [[事件timing]]
>> [[Seeking wisdom#误判心理学|😵常见的偏见]]
>> [[见贤]]
>> [[why we sleep#^ea9578|睡眠8小时]]
>> 

一张○运动图，包含时节，卦位，病症，对应药物
没事可以看看 [Quotations Archives - Page 84 of 93 - Futility Closet](https://www.futilitycloset.com/category/quotations/page/84/)

```dataviewjs

const today = DateTime.now()
const endOfYear = {
    year: today.year,
    month: 12,
    day: 1
}

const lifespan = { year: 77.7 } 
const birthday = DateTime.fromObject({
    year: 1983,
    month: 1,
    day: 1
});
const deathday = birthday.plus(lifespan)

function progress(type) {
    let value;
    
    switch(type) {
        case "lifespan": 
            value = (today.year - birthday.year) / lifespan.year * 100;
            break;
        case "year":
            value = today.month / 12 * 100
            break;
        case "month":
            value = today.day / today.daysInMonth * 100
            break;
        case "day":
            value = today.hour / 24 * 100
            break;
    }
    return `<progress value="${parseInt(value)}" max="100"></progress> | ${parseInt(value)} %`
}

dv.span(`
|  | Progress  | Percentage |
| --- | --- |:---:|
| **Year** | ${progress("year")}
| **Month**| ${progress("month")}
| **Day**| ${progress("day")}
| **Life** | ${progress("lifespan")}
`)

```





Avoid digital hoarding

