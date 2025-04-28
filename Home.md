## 1. Blazor
Blazor ist ein **Framework** von Microsoft, das es ermöglicht, interaktive Webanwendungen mit C# anstelle von JavaScript zu schreiben. Es basiert auf dem .NET-Ökosystem und nutzt WebAssembly oder SignalR, um C#-Code im Webbrowser auszuführen.

Es gibt zwei Haupttypen von Blazor-Anwendungen:

**Blazor WebAssembly**: Der C#-Code wird direkt im Browser als WebAssembly ausgeführt. Das bedeutet, dass die Anwendung ohne einen Server laufen kann, nachdem sie geladen wurde.

**Blazor Server**: Die Benutzeroberfläche wird auf dem Server gerendert und über eine Echtzeitverbindung (SignalR) an den Browser gesendet. Der Code läuft auf dem Server, aber die Interaktionen sind fast in Echtzeit.

## 2. Razor
Razor ist eine **Templating-Engine**, die von Microsoft entwickelt wurde und es ermöglicht, dynamische HTML-Seiten zu erstellen, indem C#-Code in HTML eingebettet wird. Es wird häufig in ASP.NET Core Webanwendungen verwendet, um serverseitig gerenderte Webseiten zu erstellen.

Zum Beispiel sieht ein Razor-Syntaxblock so aus:

razor
Kopieren
Bearbeiten
"<h1>"Hallo, @name!"</h1>"
Hier wird der @name-Teil mit einem C#-Wert ersetzt, der zur Laufzeit verarbeitet wird. Razor wird sowohl in Blazor als auch in ASP.NET MVC/WebPages verwendet.

## 3. WebAssembly (Wasm)
WebAssembly ist ein **binäres Format**, das es ermöglicht, **Code**, der in verschiedenen Programmiersprachen geschrieben wurde (wie C, C++, Rust oder C#), direkt im Webbrowser **auszuführen.** Es wurde entwickelt, um die **Leistung von Webanwendungen zu verbessern**, indem der Code schneller ausgeführt wird als mit herkömmlichem JavaScript.

Blazor nutzt WebAssembly, um C#-Code im Browser auszuführen, anstatt ihn auf einem Server auszuführen, was die **Interaktivität der Anwendungen verbessert** und die **Notwendigkeit für Serveranfragen reduziert.**

## 4. .NET (dotnet)
.NET ist ein **Open-Source-Framework** von Microsoft, das eine Vielzahl von Tools und Bibliotheken für die Entwicklung von Anwendungen bietet. Es unterstützt mehrere Programmiersprachen wie C#, F# und Visual Basic. Es ist für Web-, Desktop-, Mobile- und Cloud-Anwendungen geeignet.

**.NET Core **ist die plattformübergreifende Version von .NET, die sowohl auf Windows als auch auf Linux und macOS funktioniert.

**.NET Framework** ist die ursprüngliche, Windows-exklusive Version von .NET.

**.NET 5 **und darüber hinaus vereinheitlichen .NET Core und .NET Framework in einer einzigen Plattform, die plattformübergreifend funktioniert.

Im Kontext von Blazor und WebAssembly nutzt .NET die Leistungsfähigkeit von WebAssembly, um C#-Code direkt im Browser auszuführen, was eine **neue Möglichkeit für Webentwickler** bietet, Anwendungen ohne JavaScript zu erstellen.
