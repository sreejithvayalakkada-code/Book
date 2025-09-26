# Book
Here is the link to my flowchart: 
https://app.diagrams.net/#G1sxlOg35XLOLqh2D4f59_dwk_c_cJ67gK#%7B%22pageId%22%3A%22jtoUkCo_UT6V-2cV0Gse%22%7D
Here is the link to the code: 
https://onecompiler.com/java/43xtxfrnp
Here is the link to my video:
https://screenpal.com/content/video/cTQOhVnD08w?top-banner=online-recorder-details
Here is the actual code:
import java.util.Scanner;

class Book {
    private String title;
    private String author;
    private String publisher;
    private String publicationDate;

    // Setters
    public void setTitle(String title) {
        this.title = title;
    }
    public void setAuthor(String author) {
        this.author = author;
    }
    public void setPublisher(String publisher) {
        this.publisher = publisher;
    }
    public void setPublicationDate(String publicationDate) {
        this.publicationDate = publicationDate;
    }

    // Getters
    public String getTitle() {
        return title;
    }
    public String getAuthor() {
        return author;
    }
    public String getPublisher() {
        return publisher;
    }
    public String getPublicationDate() {
        return publicationDate;
    }

    // Method to print book info
    public void printInfo() {
        System.out.println("Book Information: ");
        System.out.println("   Book Title: " + title);
        System.out.println("   Author: " + author);
        System.out.println("   Publisher: " + publisher);
        System.out.println("   Publication Date: " + publicationDate);
    }
}

class Encyclopedia extends Book {
    private String edition;
    private int numPages;

    // Setters
    public void setEdition(String edition) {
        this.edition = edition;
    }
    public void setNumPages(int numPages) {
        this.numPages = numPages;
    }

    // Getters
    public String getEdition() {
        return edition;
    }
    public int getNumPages() {
        return numPages;
    }

    // Override printInfo
    @Override
    public void printInfo() {
        super.printInfo();
        System.out.println("   Edition: " + edition);
        System.out.println("   Number of Pages: " + numPages);
    }
}

public class Main {
    public static void main(String[] args) {
        Scanner scnr = new Scanner(System.in);

        // First book input
        String title = scnr.nextLine();
        String author = scnr.nextLine();
        String publisher = scnr.nextLine();
        String pubDate = scnr.nextLine();

        Book book = new Book();
        book.setTitle(title);
        book.setAuthor(author);
        book.setPublisher(publisher);
        book.setPublicationDate(pubDate);

        // Encyclopedia input
        String encTitle = scnr.nextLine();
        String encAuthor = scnr.nextLine();
        String encPublisher = scnr.nextLine();
        String encPubDate = scnr.nextLine();
        String edition = scnr.nextLine();
        int numPages = Integer.parseInt(scnr.nextLine());

        Encyclopedia encyclopedia = new Encyclopedia();
        encyclopedia.setTitle(encTitle);
        encyclopedia.setAuthor(encAuthor);
        encyclopedia.setPublisher(encPublisher);
        encyclopedia.setPublicationDate(encPubDate);
        encyclopedia.setEdition(edition);
        encyclopedia.setNumPages(numPages);

        // Print results
        book.printInfo();
        encyclopedia.printInfo();

        scnr.close();
    }
}
