Dopo aver installato Debian Buster aggiungere i repo necessari.
Nel mio file /etc/apt/source.list oltre ad aggiungere contrib non-free ho aggiunto questi:
`
# Ansible
deb http://ppa.launchpad.net/ansible/ansible/ubuntu trusty main

# Telegram
deb http://ppa.launchpad.net/atareao/telegram/ubuntu xenial main
deb-src http://ppa.launchpad.net/atareao/telegram/ubuntu xenial main

# deb-multimedia
deb http://www.deb-multimedia.org buster main non-free
`
ed ho eseguito questo comando:
`
apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 93C4A3FD7BB9C367
apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 5C808C2B65558117
apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 6A9653F936FD5529
apt-get update && apt-get -y dist-upgrade
`
Installare gli headers del kernel in uso con il comando:
`apt-get install linux-headers-$(uname -r)`
Disinstallare ogni driver nvidia e installare i Driver e Cuda prendendo i file run dal sito nvidia.com
Per disinstallare una il comando:
`apt-get purge nvidia-*`

Quando installare i driver è facile che non va a buon fine perchè è in esecuzione X.
Vedere il file /var/log/nvidia-installer.log per capire qual'è il processo e killarlo con il comando:
`kill "PID ID"`

Quando installi cuda ricordati di disabilitare i driver (li hai già installati) e volendo puoi anche togliere i sample.

Quando ti informa che devi aggiungere:
`
Please make sure that
 -   PATH includes /usr/local/cuda-10.2/bin
 -   LD_LIBRARY_PATH includes /usr/local/cuda-10.2/lib64, or, add /usr/local/cuda-10.2/lib64 to /etc/ld.so.conf and run ldconfig as root
`
puoi farlo manualmente ma lo farà anche la role ansible.
Io uso installare anche questa role [Common](https://github.com/mikysal78/common) per mia comodità (occhio a modificare le key ssh perchè ci sono le mie e di alcuni amici).

I passaggi sono:
* Aggiornare i repo di debian
* Installare gli headers del kernel
* rimuovere i driver nvidia che debian ha installato (occhio che ti ritrovi senza X, usa un notebook da remoto)
* installare i driver e cuda prendendo i file run dal sito nvidia.com
* usare la role common (facoltativo)
* usare la role ffmpeg-cuda

Se fallisce perchè non trova nvcc riavviare la macchina e rilanciare la role.