//Kazda klasa i interfejs powinny stanowic odrebny fizycznie plik. 

interface IInformacje
{
	void WyswietlInformacje() ; // interfejs wyswietlający informacje zawartne w danym obiekcie
}

class Osoba : IInformacje
{
	public enum RodzajPlci 
    {
        MEZCZYZNA   = 0x0001,
        KOBIETA     = 0x0002,
		BRAK_DANYCH = 0x0000
    };
	
	private List<Zwierzatko> o_listaZwierzatek ;
	
	public string Imie {get; private set;}
	public string Nazwisko {get; private set;}
	public int Wiek {get; private set;}
	public RodzajPlci Plec {get; private set;}
	public Adres Adres { get; private set; }
	public string AdresEmail {get; private set;}
	
	/*
		tutaj powinny znaleźć sie odpowiednie konstruktory
		zakladamy, ze płeć jest niezmienna - zatem wydaje się, że jeden z pierwszych konstruktorów powinien jako argument przyjmować własnie płeć
	*/
	
	public void UstawDane(...) {...} 
	/*
		metoda UstawDane powinna być przeciążona dla kilku wariantów argumentów
		dodatkowo powinna zawierać sprawdzenia poprawności wprowadzanych danych
		sprawdzanei poprawności dla adresu email proszę zaimplementować w klasie toolbox
	*/
	
	public void WyswietlInformacje() {...}
	
	public void AdoptujZwierza (Zwierzatko o_zwierzatko) ; 

	public static Osoba StworzOsobe() {...}
}

class Adres : IInformacje
{
    public string Ulica { get; private set; }
    public string Miasto { get; private set; }
    public string KodPocztowy { get; private set; }
    public int NrDomu { get; private set; }
	
	//tutaj powinny znaleźć sie odpowiednie konstruktory
	
	public void WyswietlInformacje() {...}
	public void UstawDane(...) {...}
	/*
		metoda UstawDane powinna być przeciążona dla kilku wariantów argumentów
		dodatkowo powinna zawierać sprawdzenia poprawności wprowadzanych danych
		sprawdzanie poprawności dla kodu pocztowego proszę zaimplementować w klasie toolbox
	*/

}

abstract class Zwierzatko : IInformacje
{
	public enum RodzajZwierzatka
    {
        DOMOWE      = 0x0001,
        HODOWLANE   = 0x0002,
		BRAK_DANYCH = 0x0000
    };
		
	public string Imie {get; private set; }
	public int Wiek {get; private set; }
	
	//tutaj powinny znaleźć sie odpowiednie konstruktory

	public void UstawDane(...) {...}
	/*
		metoda UstawDane powinna być przeciążona dla kilku wariantów argumentów
		dodatkowo powinna zawierać sprawdzenia poprawności wprowadzanych danych
	*/
	
	/*
		metody abstrakcyjne nie posiadają w klasie , w której zostały zdefioniowane swoich deklaracji - jedynie nagłówek
		każda klasa, która będzie dziedziczyła z klasy potomnej 
	*/
	
	public abstract string GatunekZwierzatka ();
	public abstract string RasaZwierzaka() ;	
	public abstract void NiechZwierzCosPowie() ;
	
	public virtual void WyswietlInformacje() {...};
	//ta metoda moze wyswietlic podstawowe informacje o zwierzaku
}

/*
	następnie dziedzicząc z klasy podstawowej powinniśmy stworzyć kilka klas reprezentujących konkretne zwierzaki,
	np. 
	class Pies : Zwierzatko { ... }
	class Kot : Zwierzatko { ... }
	
	Proszę spróbować również zaimplementować klasy, które będą reprezentować konkretne rasy,
	np.
	
	class Labrador : Pies {...}
	
*/

class Zwierzyniec : IInformacje
{
	private static Zwierzyniec o_instancja;	
	private List<Zwierzatko> o_listaZwierzatek ;
	
	//tutaj powinny znaleźć sie odpowiedni konstruktor
	
	public static Zwierzyniec Instancja() {...}
	//statyczna funkcja, ktora powinna w odpowiedni sposob (jeśli to wymagane) zainicjować instancję klasy Zwierzyniec/lub zwrócić już zainicjowaną
	
	public Zwierzatko DodajZwierzatko(Zwierzatko o_zwierzatko) {...}
	//metoda dodaje zwierzaka przekazanego jako argument 
		
	public Zwierzatko PobierzZwierzatko(int i_indeksZwierzatka) {...}
	//pobieramy zwierzaka z listy - jednoczesnie go z niej usuwajac - metoda powinna być "odporna" na błędy	
	
	public void WyswietlInformacje() {...};
	//ta metoda wyświetli listę dostępnych zwierzaków z informacją o indeksie, pod którym zwierzak występuje
}