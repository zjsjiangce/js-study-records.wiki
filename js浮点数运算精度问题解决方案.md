//加法
function add(arg1,arg2){
var r1,r2,m;   
    try{r1=arg1.toString().split(".")[1].length}catch(e){r1=0}   
    try{r2=arg2.toString().split(".")[1].length}catch(e){r2=0}   
    m=Math.pow(10,Math.max(r1,r2))   
    return (arg1*m+arg2*m)/m   
}


//减法
function sub(arg1,arg2){
    return add(arg1,-arg2)
}


//乘法
function mul(arg1,arg2){
var m=0,s1=arg1.toString(),s2=arg2.toString();   
    try{m+=s1.split(".")[1].length}catch(e){}   
    try{m+=s2.split(".")[1].length}catch(e){}   
    return Number(s1.replace(".",""))*Number(s2.replace(".",""))/Math.pow(10,m)   
}


//除法  
function div(arg1,arg2){
var t1=0,t2=0,r1,r2;   
    try{t1=arg1.toString().split(".")[1].length}catch(e){}   
    try{t2=arg2.toString().split(".")[1].length}catch(e){}   
    with(Math){   
        r1=Number(arg1.toString().replace(".",""))   
        r2=Number(arg2.toString().replace(".",""))   
        return (r1/r2)*pow(10,t2-t1);   
    }   
}

//四舍五入保留n位小数(n=0,四舍五入取整)

function reserve_decimal(number,n){
    var getNumber,
        digitLength,
        reserveDigit,
        judgeDigit,
        initNumber=number.toString().split(".")[0],
        decimalNumber=number.toString().split(".")[1];
    try{digitLength=number.toString().split(".")[1].length}catch(e){}
    if(n<=digitLength&&n>0){
        reserveDigit=decimalNumber.slice(0,n);
        judgeDigit=decimalNumber.slice(n,n+1);
        if(Number(judgeDigit)>4){
            reserveDigit=Number(reserveDigit)+1;
            getNumber=Number(initNumber+'.'+reserveDigit);
        }else{
            reserveDigit=Number(reserveDigit);
            getNumber=Number(initNumber+'.'+reserveDigit);
        }
        return getNumber
    }else if(n<=digitLength&&n==0){
        judgeDigit=decimalNumber.slice(0,1);
        if(Number(judgeDigit)>4){
            getNumber=Number(initNumber)+1;
        }else{
            getNumber=Number(initNumber);
        }
        return getNumber
    }else{
        return number
    }
}