- ```from bible import Passage```
- ```passage = Passage(passage="Sirach 1:1-11", source="rsv")```
- ```html = passage.html``` html version
- ```text = passage.text``` text version 
- ```print(html)```
- ```print(text)```

Sources currently available: `nrsv`, `esv`, `rsv`, `kjv`, `nabre`, `niv`
ESV and RSV are tested for formatting quality. Others are experimental.