Questa pagina è per me per futura memoria, di come si naviga una shell con ssh, sperando che tenendo qua le cose un po' mi ricordi...

## ssh (Secure Shell) 
è un modo per connettere la tua shell dei comandi ad un computer remoto, con un protocollo criptografato. Dopo che hai inserito `ssh [username]` ti viene chiesta la password. Dopo di che sei dentro!

## Comandi base
* `ls`: lista dei file nella cartella in cui sei
* `cd [folder]`: vai a una sottocartella rispetto alla cartella in cui sei. 
> Se non inserisci niente al posto di folder, ritorna nella cartella più alta possibile

> Se usi `cd ..`, ritorna alla cartella precedente
* `ll` ti dà i nomi dei files e le loro date di creazione; just like `ls` but fancier.
* `pwd` dove sono come percorso in questo momento.

Se vuoi indicare la cartella attuale come quella da indicare in un path basta un `.`

## Scp (Copiare con SSH)

Sei sul tuo dispositivo e vuoi copiare un file in remoto; in remoto, quando tu accedi hai un certo account (ad esempio _lori_) su un certo ip (esempio _111aaa.ru.it_). Quindi se voglio copiare un certo file con un percorso generico remoto , verso un percorso generico locale basta (lo so è incredibile per quanto è facile) 

`scp [user]@[ip]:[path]\[filenameremoto] [pathlocale]`

quindi nell'esempio di prima 

`scp lori@111aaa.ru.it: Users\lori\altracartella\[filenameremoto] User\Desktop`