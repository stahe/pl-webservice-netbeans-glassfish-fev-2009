# Usługa internetowa Java EE z wykorzystaniem NetBeans 6.5 i GlassFish

👉 **Powiązany samouczek:**
[Tworzenie usługi internetowej Java EE przy użyciu środowiska NetBeans 6.5 i serwera Java EE GlassFish](https://stahe.github.io/pl-webservice-netbeans-glassfish-fev-2009/)

---

## 📌 Cel samouczka

W niniejszym samouczku opisano kroki niezbędne do **stworzenia i wdrożenia usługi internetowej Java EE (J2EE)** przy użyciu:

* środowiska IDE **NetBeans 6.5**
* zintegrowanego serwera aplikacji **GlassFish**

Pokazano również, w jaki sposób można opracować i przetestować **różne rodzaje klientów** korzystających z tej usługi internetowej:

* klient Java
* klient C#
* klient ASP.NET
* klient Flex

Kod nie jest wyjaśniany wiersz po wierszu. Niniejszy dokument jest zatem przeznaczony dla programistów, którzy mają już pewne doświadczenie w zakresie:

* Java EE
* EJB 3
* JPA
* NetBeans

---

## 🛠️ Wykorzystywane środowisko i narzędzia

### Baza danych

* **MySQL 5**
  [http://www.mysql.com/](http://www.mysql.com/)

### Środowisko programistyczne Java

* **NetBeans 6.5**
  [http://www.netbeans.org/](http://www.netbeans.org/)

### Środowisko programistyczne Microsoft

* **Visual Studio Express 2008 SP1** (C# i Web)
  [http://www.microsoft.com/Express/](http://www.microsoft.com/Express/)

### Tworzenie aplikacji w Flexie

* **Adobe Flex Builder 3**
  [https://www.adobe.com/](https://www.adobe.com/)

* **Adobe Flash Player**
  [http://www.adobe.com/fr/products/flashplayer/](http://www.adobe.com/fr/products/flashplayer/)

### Serwer WWW

* **Apache (poprzez WampServer)**
  [http://www.wampserver.com/](http://www.wampserver.com/)

---

## 🏗️ Treść szkolenia

Samouczek obejmuje między innymi:

* Projektowanie usługi internetowej Java EE
* Wdrożenie na serwerze GlassFish
* Dostęp do danych za pośrednictwem JPA
* Korzystanie z serwisu internetowego w różnych środowiskach technologicznych:

  * Java SE
  * .NET (C#, ASP.NET)
  * Flex

Zakłada się, że podstawowe pojęcia (EJB3, JPA, architektura Java EE) są znane lub zostały omówione w dodatkowych źródłach, do których odwołuje się niniejszy samouczek.

---

## 🎯 Grupa docelowa

Niniejszy dokument jest przeznaczony przede wszystkim dla:

* Studentów zajmujących się tworzeniem aplikacji w środowisku Java EE
* Programistów pragnących zgłębić zagadnienie interoperacyjności między Java EE a .NET
* Wszystkich, którzy chcą zaimplementować usługę internetową SOAP w klasycznym środowisku Java EE

---

## 📎 Uwagi

* Samouczek kładzie nacisk na **praktyczną implementację**, a nie na szczegółowe wyjaśnienie kodu.
* Samouczek został napisany w kontekście technologicznym końca lat 2000. (NetBeans 6.5, GlassFish, Flex).
