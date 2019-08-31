    def formattann(self):
        with codecs.open(self.after_path,'w',encoding='utf-8') as ff:
            with codecs.open(self.origin_path,'r',encoding='utf-8-sig') as f:
                for line in f.readlines():
                    if(line.strip()!=''):
                        line_dict=json.loads(line)
                        f1= codecs.open(line_dict['path'],encoding='utf-8-sig')
                        origin_text=f1.read()
                        outputs=line_dict['outputs']
                        annotation=outputs['annotation']
                        entities=annotation['T']
                        label_text=['O' for _ in range(len(origin_text))]
                        for entity in entities:
                            if len(entity) > 0:
                                label_type=entity['name']
                                start_pos=entity['start']
                                end_pos=entity['end']
                                label_text[start_pos]='B_'+label_type
                                for j in range(start_pos+1,end_pos):
                                    label_text[j]='I_'+label_type
                        for ii in range(len(origin_text)):
                            ff.write(origin_text[ii] + ' ' + str(label_text[ii]) + '\n')
                            if(origin_text[ii] in '!?。;'):
                                ff.write('\n')
        ff.close()


import re

ff = open("rawdata.txt",'r',encoding='utf8')
fh = open("processdata.txt",'a+',encoding='utf8')
strs=ff.read()
ss=re.sub("\t","",strs)
ss=re.sub("．", ".", ss)
titles=re.findall("\d+\.[\u4e00-\u9fa5]+",ss)
lines=re.split("\d+\.[\u4e00-\u9fa5]+",ss)
i=0
tsv_list = []
for li in lines:
    if len(li) > 0:
        s1=re.split("\问诊\d+",li)
        s2=re.split("\d+\.",titles[i+1])
        for sx in s1:
            sx = re.sub("\n", "", sx)
            if len(sx)> 0:
                tsv_str = s2[1]+'\t'+sx
                tsv_list.append(tsv_str)
                fh.write(tsv_str+'\n')
        if i< len (titles)-2:
          i=i+1
print(tsv_list)
fh.close()
ff.close()