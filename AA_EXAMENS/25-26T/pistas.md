El tema Bind Mounts me esta costant bastnat... En el exercici 2.6 ens ho tornen a mencionar i la IA me esta fent una guia... La idea es que montem tot el boot i sistema per a fer un reboot i tenir el Debian real (guardat al disc), passarlo al SO operatiu... Ara el que tenim es un SO basic a la RAM...

no nomes serveix per a intsalar! Tambe per a recuperar els SO del disc!

1. Primer creem la nova arrel amb mkdir i montem les noves carpetes del sistema en les diferens particions i devs
```
mkdir -p /linux
mount /dev/sda2 /linux
mount /dev/sda1 /linux/boot/efi
mount /dev/sda3 /linux/usr/local
mount /dev/sda4 /linux/home
```
verificacio amb `ls /linux/boot/efi`

2. Montem les carpetes amb el loop al sistema (Son de aquests directoris que son com clonats de la RAM... exposen el kernel i no ocupen espai real al disc):
```
for i in /dev /dev/pts /proc /sys /run; do
  mount -B $i /linux/$i
done
```

verificacio amb `ls /linux/dev/sda*`

3. Ara el que fem es portar el nostre directori /linux com a root, installar el grub (? no se el que es del tot). I posar les contrasenyes dels 2 users

```bash
chroot /linux
grub-install --target=x86_64-efi /dev/sda
update-grub
passwd root
passwd aso
```

4. Reboot + login

```
exit
umount -R /linux
reboot
```
