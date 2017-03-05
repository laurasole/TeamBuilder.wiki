Welcome to the TeamBuilder wiki!

import sys
sys.argv[1]

doc='dad.txt'
def reg(doc):
    f=open(doc,'r')
    g=f.read()
    g=g.split('\n')
    
    for i in range(len(g)):
        g[i]=g[i].split(',')
#contador
    n1=0
    n2=0
    n3=0
    ll1=[]
    ll2=[]
    ll3=[]
    for persona in g:
        if persona[-1]=='1':
            ll1.append(persona)
            n1=n1+1
        elif persona[-1]=='2':
            ll2.append(persona)
            n2=n2+1
        else:
            ll3.append(persona)
            n3=n3+1
#ordena
    ln1=ll1[:]
    for p in range(len(ln1)):
        b=0
        for skill in ln1[p]:
            if skill=='buit':
                b=b+1
        ln1[p]=[b]+ln1[p]
    ln1.sort()
    ln1.reverse()
    
#emparellament1
    dicc={}
    if n1%4==0:
        limit=n1//4
        cop=0
        while cop<limit:
            grup=ln1[0][-2]+ln1[1][-2]+ln1[2][-2]+ln1[3][-2]
            dicc[ln1[0][1]]=grup
            dicc[ln1[1][1]]=grup
            dicc[ln1[2][1]]=grup
            dicc[ln1[3][1]]=grup
            ln1.pop(0)
            ln1.pop(0)
            ln1.pop(0)
            ln1.pop(0)
            grup=''
            cop=cop+1
    
    elif n1%4==1:
        if n1==1:
            if n2!=0:
                dicc[ll2[0][0]]=ll2[0][-2]
                for par in range(len(ll2)):
                    if par==0:
                        if ll2[par][-2]==ll2[0][-2]:
                            dicc[ll2[par][0]]=ll2[0][-2]
                            dicc[ln1[1]]=112[0][-2]
                            ll2.pop(0)
                            ll2.pop(par-1)

            else:
                if n3!=0:
                    dicc[ll3[0][0]]=ll3[0][-2]
                    for par in range(len(ll3)):
                        if par!=0:
                            if ll3[par][-2]==ll3[0][-2]:
                                dicc[ll3[par][0]]=ll3[0][-2]
                                dicc[ln1[1]]=113[0][-2]
                                ll3.pop(0)
                                ll3.pop(par-1)

                        else:
                            dicc[ln1[1]]="Sorry, but we cant provide you a team"
                
    elif n1%4==2:
        ln1[-1][-2]=ln1[-1][-2]+ln1[-2][-2]
        ln1[-2][-2]=ln1[-1][-2]
        ll2.append(ln1[-1])
        ll2.append(ln1[-2])
        limit=n1//4
        cop=0
        while cop<limit:
            grup=ln1[0][-2]+ln1[1][-2]+ln1[2][-2]+ln1[3][-2]
            dicc[ln1[0][1]]=grup
            dicc[ln1[1][1]]=grup
            dicc[ln1[2][1]]=grup
            dicc[ln1[3][1]]=grup
            ln1.pop(0)
            ln1.pop(0)
            ln1.pop(0)
            ln1.pop(0)
            grup=''
            cop=cop+1
    else:
        ln1[-1][-2]=ln1[-1][-2]+ln1[-2][-2]+ln1[-3][-2]
        ln1[-2][-2]=ln1[-1][-2]
        ln1[-3][-2]=ln1[-1][-2]
        ll3.append(ln1[-1])
        ll3.append(ln1[-2])
        ll3.append(ln1[-3])
        limit=n1//4
        cop=0
        while cop<limit:
            grup=ln1[0][-2]+ln1[1][-2]+ln1[2][-2]+ln1[3][-2]
            dicc[ln1[0][1]]=grup
            dicc[ln1[1][1]]=grup
            dicc[ln1[2][1]]=grup
            dicc[ln1[3][1]]=grup
            ln1.pop(0)
            ln1.pop(0)
            ln1.pop(0)
            ln1.pop(0)
            grup=''
            cop=cop+1
#aparellament2
def suma(v1,v2):
    v1.sort()
    v2.sort()
    v3=[]
    a=0
    b=0
   # print(v1)
    #print(v2)
    while a<(len(v1[a][3:])) and b<(len(v1[a][3:])):
        if v1[a]==v2[b]:    
            if v1[a]!='Buit':
                v3.append(v1[a])
            a=a+1
            b=b+1
        elif v1[a]<v2[b]:
            if v1[a]!='Buit':
            

                v3.append(v1[a])
            a=a+1 
        else: 
            if v2[b]!='Buit':
                v3.append(v2[b])
               
            b=b+1     
             
    return (v3)
#print (suma(list[0][1:6],list[1][1:6]))
def funciounir2(list2):
    laux=[]
       
    for i in range (len(list2)):
        j=i+1
        while j<len(list2):
    
               if list2[i][-2]==list2[j][-2]:
                   sumak=suma(list2[i][1:6],list2[j][1:6])
                   laux.append([sumak,list2[i][-2],list2[i][-1]])
                   #laux.append(list2[i][-2])
                   #laux.append(list2[i][-1])
               j=j+1                   
            
    return(laux)
            
            
    

nom=dicc[sys.argv[1]]
print sys.argv[1]
reg(doc)