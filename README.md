# library.py
import psycopg2

DB_PARAMS = {
    "dbname": "library_db",
    "user": "postgres",
    "password": "password",
    "host": "localhost",
    "port": 5432
}

def add_book(title, author):
    conn = psycopg2.connect(**DB_PARAMS)
    cur = conn.cursor()
    cur.execute("INSERT INTO books(title, author) VALUES (%s, %s);", (title, author))
    conn.commit()
    cur.close()
    conn.close()
    print(f"Book added: {title} by {author}")

def search_books(author):
    conn = psycopg2.connect(**DB_PARAMS)
    cur = conn.cursor()
    cur.execute("SELECT title FROM books WHERE author=%s;", (author,))
    results = cur.fetchall()
    print("Books by", author, ":", results)
    cur.close()
    conn.close()

if __name__ == "__main__":
    add_book("1984", "George Orwell")
    search_books("George Orwell")
