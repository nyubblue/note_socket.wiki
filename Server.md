InputStream input = socket.getInputStsream();
DataInputStream in = new DataInputtStream(new BufferedInputStream(input));

OutputStreaem output = socket.getOutputStream();
PrintWriter write = new PrintWriter(output, true);

byte[] file = new byte[FILE_SIZE];

File file = new File("file.txt");
FileOutputStream os = new FileOutputStream(file);
BufferedOutputStream bos = new BufferedOutputStream(os);
in.read(filedata, 0, filedata.length);
bos.write(filedata);
bos.flush();
bos.close

InputStream inp = new FileInputStream(file);
try(BufferedReader br = new BufferedReader(new InputStreamReaeder(inp));) {
String st;
while((st= br.readLine()) != null ) {
 //todo
 }
}