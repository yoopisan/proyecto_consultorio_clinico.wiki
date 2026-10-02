# Diagramas de clase.
<img width="553" height="715" alt="image" src="https://github.com/user-attachments/assets/782b3c2c-da6c-4302-ad30-67d46a0e8c72" />
<img width="559" height="720" alt="image" src="https://github.com/user-attachments/assets/9b4db093-7360-4b1f-ae88-e2ab4b186bcc" />
<img width="563" height="700" alt="image" src="https://github.com/user-attachments/assets/e1e6b029-5e8a-4fc0-8453-dbd9ff186862" />
<img width="931" height="1427" alt="image" src="https://github.com/user-attachments/assets/716c54e1-47a7-4088-b497-86cff066925f" />
<img width="940" height="593" alt="image" src="https://github.com/user-attachments/assets/e51986d9-9239-4a5d-968b-f33791f4b92d" />
<img width="528" height="331" alt="image" src="https://github.com/user-attachments/assets/acb5ff49-5401-4175-9f56-10541613491e" />

# Diseño de clases.
En el diseño de las clases opté por lo siguiente:
-	Principal
-	Doctor
-	Paciente
-	Cita
-	ArchivoCSV

Cada una con sus correspondientes atributos que vienen desglosados a continuación.

## Clase Doctor
Nombre
Doctor
Atributos
- id : String
- nombreCompleto : String
- especialidad : String
Métodos
+ Doctor(id, nombreCompleto, especialidad)
+ getId() : String
+ getNombreCompleto() : String
+ getEspecialidad() : String
+ setNombreCompleto(nombreCompleto : String)
+ setEspecialidad(especialidad : String)
+ toString() : String

## Clase Paciente
Nombre
Paciente
Atributos
- id : String
- nombreCompleto : String
Métodos
+ Paciente(id, nombreCompleto)
+ getId() : String
+ getNombreCompleto() : String
+ setNombreCompleto(nombreCompleto : String)
+ toString() : String

## Clase Cita
Esta clase tendrá los datos propios de la cita y las referencias al doctor y paciente.
Atributos
- id : String
- fechaHora : String
- motivo : String
- doctor : Doctor
- paciente : Paciente
Métodos
+ Cita(id, fechaHora, motivo, doctor, paciente)
+ getId() : String
+ getFechaHora() : String
+ getMotivo() : String
+ getDoctor() : Doctor
+ getPaciente() : Paciente
+ setFechaHora(fechaHora : String)
+ setMotivo(motivo : String)
+ toString() : String

## Clase ArchivoCSV
Esta sería una clase auxiliar para encargarse de guardar y cargar los datos.
Nombre
ArchivoCSV
Métodos
+ guardarDoctor(doctor : Doctor)
+ guardarPaciente(paciente : Paciente)
+ guardarCita(cita : Cita)
+ cargarDoctores() : List<Doctor>
+ cargarPacientes() : List<Paciente>
+ cargarCitas() : List<Cita>
La razón de tener esta clase es que el documento indica que la información deberá almacenarse en archivos, preferentemente CSV.

## Clase Principal
Será la clase que controle el programa.
Atributos
- doctores : List<Doctor>
- pacientes : List<Paciente>
- citas : List<Cita>
Métodos
+ main(args : String[])
+ iniciarSistema()
+ mostrarMenu()
+ registrarDoctor()
+ registrarPaciente()
+ crearCita()
+ consultarDoctores()
+ consultarPacientes()
+ consultarCitas()
+ salir()