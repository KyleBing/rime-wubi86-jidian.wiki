> 2021-09-22

## 需要修改的配置
需要配置 schema 文件的两个地方 `punctuator` `recognizer`

```yaml
punctuator:
  import_preset: symbols
```

```yaml
recognizer:
  import_preset: default
  patterns:
    punct: "^/([0-9]+[a-z]*|[a-z]+)$"
```


## 例子
这样设置之后，就可以使用输入法自带的一些标点，不是基于码表的，如：

注音

<img width="300" src="https://user-images.githubusercontent.com/12215982/134290996-d65fcb0a-303a-4d11-8905-840f614ca8fd.jpg"/>


希腊

<img width="300" src="https://user-images.githubusercontent.com/12215982/134291024-7df6073c-ec5a-420c-bcd1-2e63ea33d04b.jpg"/>


罗马

<img width="300" src="https://user-images.githubusercontent.com/12215982/134291050-919aca1e-4250-4328-b8d3-33e97b6af80e.jpg"/>


单位

<img width="350" src="https://user-images.githubusercontent.com/12215982/134291069-5f525041-283c-483b-acce-82c70cc3351d.jpg"/>


## 其它
这样做会影响自定义标点的输入：
标点的输入，Rime 输入法默认情况下会对应好多，比如

<img width="350" src="https://user-images.githubusercontent.com/12215982/134292562-4297480e-cc3c-4ba7-b3ce-f5f28e9b300b.jpg"/>

而我这个库的输入方案是按 <kbd>[</kbd> 的时候直接输入 `【`，因为其它符号我也用不到，不喜欢再选择一遍就直接输入了。
这个符号的配置是写在输入法默认配置文件 `default.custom.yaml` 中的，这样，所有指定了 `punctuator: default` 的方案都会使用这个符号输入的配置。