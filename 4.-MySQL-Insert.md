import mysql.connector

`code`
	    
    def insert(self, nombre, email):
        try:
            self.connect()
            query = ("INSERT INTO personas (nombre,email) values(%s,%s);")
            values = (nombre, email)
            self.cursor.execute(query, values)
            self.cnx.commit()
            self.cursor.close()
            self.cnx.close()
            return True
        except Exception as e:
            print(e)
            return False