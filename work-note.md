   //闭合标签的转换 －－替换吊对象中的标签符号然后保存
    transformInputText(data) {
        for(let key in data)
        {
            if (typeof data[key] ==="string" && data[key].length>0) {
                data[key] = data[key].replace(new RegExp("<","g"),"&lt;").replace(new RegExp(">","g"),"&gt;");
            }
        } 
        return data
    },
