[[Home]]


La instal·lació de Registre fonamentalment es pot realitzar de tres formes diferents:

* A partir d'una Màquina Virtual
* A partir d'un Binari (.ear)
* Compilant el codi font

Màquina Virtual
===============
<table border=0><tr><td>
En aquest cas, ja és una instal·lació completa de Registre realitzada en una [Màquina Virtual](http://ca.wikipedia.org/wiki/M%C3%A0quina_virtual). Aquest sistema ofereix un Sistema Operatiu Linux (distribució Ubuntu 12), amb un entorn ja preconfigurat de desenvolupament (eines com java i ant) i producció (PostgreSQL i JBOSS).<br>
Podeu trobar aquestes màquines virtual en la [zona de binaris de Registre](https://github.com/GovernIB/registre/tree/binaris) en la següent ruta /registre-x.y/registre-x.y.z/vmware/ubuntu/. És molt recomanable llegir el document readme_ca.txt que trobareu en aquest directori ja que aquí s'explica com posar en marxa la màquina virtual.
</td>
<td>
<a href="https://raw.githubusercontent.com/GovernIB/registre/binaris/projectinfo_Attachments/screenshots/attachment/mv_registre3.png" target="_blank">
<img src="https://raw.githubusercontent.com/GovernIB/registre/binaris/projectinfo_Attachments/screenshots/attachment/mv_registre3_thumb.png"/>
</a>
</td>
</tr>
</table>

Binari EAR
==========

Si tenim una màquina preconfigurada amb una instal.lació de Java, JBoss i una base de dades (PostgreSQL o Oracle) llavors només hem de descarregar-nos el fitxer que encapsula tota l'aplicació Registre (fitxer ear) i els fitxers de configuració. <br>
Podeu trobar aquests fitxers en la [zona de descarrègues de Registre](http://sourceforge.net/projects/registre/files/)  en la següent ruta /registre-x.y/registre-x.y.z/bin/ dins d'un zip.<br>
Per posar-ho tot en marxa s'han de seguir les instruccions que es descriuen dins del document "Guia_Rapida_de_Instalacio_de_Registre.pdf" que es pot trobar dins del mateix directori 'bin' o dins del subversion accedint a aquest enllaç: [Manual_Instalacio_RegWeb3](https://github.com/GovernIB/registre/raw/master/doc/pdf/Manual_Instalacio_RegWeb3.pdf).

Compilació
==========

Aquesta forma és la que seguirem si volem desenvolupar sobre el producte o fer proves de modificació del codi font. El sistema haurà d'estar configurat amb algun [JDK de java](http://www.oracle.com/technetwork/java/javase/downloads/index.html) (no JRE) i amb [maven](maven.apache.org).<br>
Per compilar s'han de seguir les instruccions que es detallen en l'Annex del document "Guia_Rapida_de_Instalacio_de_Registre.pdf" que es pot trobar accedint a aquest enllaç: [Manual_Instalacio_RegWeb3](https://github.com/GovernIB/registre/raw/master/doc/pdf/Manual_Instalacio_RegWeb3.pdf).