# EXAMEN2B2

Solucion al ejercicio 2

Definimos el case class

```scala
package exparcial

case class Ataque(
                 id: Int,
                 Tipo_Ataque: String,
                 IP_Origen: String,
                 IP_Destino: String,
                 Severidad: String,
                 Pais_Origen: String,
                 Pais_Destino: String,
                 Fecha_Ataque: String,
                 Duracion_Minutos: Int,
                 Contenido_Sensible_Comprometido: String
                 )

```

Figura 1

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/5403f0f7-69b4-47d2-b44d-caca84b42a01" />

Object

```scala
package exparcial

import java.sql.{Connection, DriverManager, PreparedStatement, ResultSet}
import scala.io.Source
import java.io.File

object AtaqueCSV {

  val url = "jdbc:mysql://localhost:3306/ataques_informaticos?useSSL=false&serverTimezone=UTC"
  val user = "root"
  val password = "1234javi"

  val RUTA_CSV = "src/main/resources/data/ataques.csv"

  def main(args: Array[String]): Unit = {

    val archivo = new File(RUTA_CSV)
    if (!archivo.exists()) {
      println(" No se encuentra el archivo CSV")
      return
    }

    crearTabla()

    val ataques = leerCSV(RUTA_CSV)
    println(s" Leídos ${ataques.length} registros del CSV")

    val insertados = insertarAtaques(ataques)
    println(s" Insertados $insertados registros")

    val todos = obtenerTodosAtaques()
    mostrarAtaques(todos)
  }

  // ---------------- TABLA ----------------
  def crearTabla(): Unit = {
    val sql =
      """
        |CREATE TABLE IF NOT EXISTS ataque (
        | id INT PRIMARY KEY,
        | tipo_ataque VARCHAR(100),
        | ip_origen VARCHAR(20),
        | ip_destino VARCHAR(20),
        | severidad VARCHAR(20),
        | pais_origen VARCHAR(30),
        | pais_destino VARCHAR(30),
        | fecha_ataque VARCHAR(30),
        | duracion_minutos INT,
        | contenido_sensible_comprometido VARCHAR(5)
        |)
        |""".stripMargin

    val conn = DriverManager.getConnection(url, user, password)
    conn.createStatement().execute(sql)
    conn.close()
  }

  // ---------------- CSV ----------------
  def leerCSV(ruta: String): List[Ataque] = {
    val source = Source.fromFile(ruta)
    val lineas = source.getLines().drop(1)

    val datos = lineas.map { l =>
      val c = l.split(",").map(_.trim)
      Ataque(
        c(0).toInt,
        c(1),
        c(2),
        c(3),
        c(4),
        c(5),
        c(6),
        c(7),
        c(8).toInt,
        c(9)
      )
    }.toList

    source.close()
    datos
  }

  // ---------------- INSERT ----------------
  def insertarAtaques(lista: List[Ataque]): Int = {
    val sql =
      """INSERT INTO ataque VALUES (?,?,?,?,?,?,?,?,?,?)"""

    val conn = DriverManager.getConnection(url, user, password)
    val ps = conn.prepareStatement(sql)

    lista.foreach { a =>
      ps.setInt(1, a.id)
      ps.setString(2, a.Tipo_Ataque)
      ps.setString(3, a.IP_Origen)
      ps.setString(4, a.IP_Destino)
      ps.setString(5, a.Severidad)
      ps.setString(6, a.Pais_Origen)
      ps.setString(7, a.Pais_Destino)
      ps.setString(8, a.Fecha_Ataque)
      ps.setInt(9, a.Duracion_Minutos)
      ps.setString(10, a.Contenido_Sensible_Comprometido)
      ps.addBatch()
    }


    val res = ps.executeBatch().sum
    conn.close()
    res
  }

  // ---------------- SELECT ----------------
  def obtenerTodosAtaques(): List[Ataque] = {
    val conn = DriverManager.getConnection(url, user, password)
    val rs = conn.createStatement().executeQuery("SELECT * FROM ataque")

    var lista = List[Ataque]()

    while (rs.next()) {
      lista ::= Ataque(
        rs.getInt(1),
        rs.getString(2),
        rs.getString(3),
        rs.getString(4),
        rs.getString(5),
        rs.getString(6),
        rs.getString(7),
        rs.getString(8),
        rs.getInt(9),
        rs.getString(10)
      )
    }

    conn.close()
    lista.reverse
  }

  // ---------------- MOSTRAR ----------------
  def mostrarAtaques(lista: List[Ataque]): Unit = {
    println("\n===== ATAQUES REGISTRADOS =====")
    lista.foreach { a =>
      println(s"${a.id} | ${a.Tipo_Ataque} | ${a.Severidad} | ${a.Pais_Origen} -> ${a.Pais_Destino}")

    }
    println(s"Total registros: ${lista.length}")
  }
}


```

Base de Datos

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/899dc54e-9465-4550-98d5-0578985d606a" />
 
 Base De datos

```codigo
create table ataque(
	id INT PRIMARY KEY,
    Tipo_Ataque VARCHAR(100) NOT NULL,
    IP_Origen VARCHAR(15) NOT NULL,
    IP_Destino VARCHAR(15) NOT NULL,
    Severidad VARCHAR(15) NOT NULL,
    Pais_Origen VARCHAR(15) NOT NULL,
    Pais_Destino VARCHAR(15) NOT NULL,
    Fecha_Ataque TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    Duracion_Minutos INT NOT NULL,
    Contenido_Sensible_Comprometido VARCHAR(5) NOT NULL
);
```

