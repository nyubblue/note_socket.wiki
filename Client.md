File file = new File(uri);
InputStream fileIn = new FileInputStream(file);

OutputStream out = clientSocket.getOutputStream();

byte[] arr = new byte[(int) file.length];
BufferedInputStream bis = new BufferedInputStream(fileIn);

//convert file to bytes array
bis.read(arr, 0, arr.length);
bis.close();

out.write(arr, 0, arr.length);