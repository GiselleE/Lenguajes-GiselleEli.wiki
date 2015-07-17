Dar clic sobre el boton que quiero que me haga ñla accion


  private void botoncargarusuariosActionPerformed(java.awt.event.ActionEvent evt) {                                                    
        
        GeneradorDeUsuarios gen=new GeneradorDeUsuarios();
        tablausuarios.setModel(new DefaultTableModel(new String[]{"Nombre","Edad:","Email:"}, gen.getUsuarios().size()));
        int fila=0;
        for(Usuario u:gen.getUsuarios()){
            tablausuarios.setValueAt(u.getNombre(), fila, 0);
            tablausuarios.setValueAt(u.getEdad(), fila,1);
            tablausuarios.setValueAt(u.getEmail(), fila, 2);
            fila++;
            
        }