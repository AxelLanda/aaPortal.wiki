USE [DIGIENT]
GO
/****** Object:  StoredProcedure [dbo].[EstadoCuentaEnc_VistaNoMercadeable]    Script Date: 28/03/2019 08:44:38 a.m. ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE  PROCEDURE [dbo].[EstadoCuentaEnc_VistaNoMercadeable] 
  @Lv_FechaCorte DATE,
  @Pn_NumeroCuenta int,
  @Pv_tipoReporte char,
  @Pn_result INT OUTPUT
AS
/*************************************************************
 DESCRIPCION: Procedimiento para generar los estados de cuenta
 de tarjeta de creditos de cada corte.

 REVISIONES:
 Ver	Fecha		    Autor			    Descripcion
 ====	==========	============	==========================
 1.0	28/03/2019	alanda	    Creacion del procedimiento   
*************************************************************/  
BEGIN
	
	BEGIN TRY
		BEGIN TRANSACTION EC
			----------------------------------------------------------------
			INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
			SELECT 
			GETDATE() 
			,'EstadoCuentaNuevo'
			,'EstadoCuentaEnc_Vista'
			,'Agregar a tabla EstadoCuentaVista_Enc_fFecha'
			,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
			,CONVERT(VARCHAR(25),SYSTEM_USER)
			----------------------------------------------------------------
		/*	INSERT INTO dbo.EstadoCuentaVista_Enc_fFecha (
				AnclaMes
				,FechaCorte
				,tipoReporte
				,MesNombre
				,Anio
				,Mes
				,Dia
				,Total
			) 
			SELECT 
				AnclaMes
				,FechaCorte
				,tipoReporte
				,[VASA].[dbo].[mesLetras](MONTH(FechaCorte)) MesNombre
				,YEAR(FechaCorte) Anio
				,MONTH(FechaCorte) Mes
				,DAY(FechaCorte) Dia
				,COUNT(0) Total
			FROM dbo.EstadoCuentaPrevia_Enc
			WHERE FechaCorte = @Lv_FechaCorte
			and NumeroCuenta = @Pn_NumeroCuenta
			and tipoReporte = @Pv_tipoReporte
			GROUP BY
				AnclaMes
				,FechaCorte
				,tipoReporte
    
			----------------------------------------------------------------
			INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
			SELECT 
			GETDATE() 
			,'EstadoCuentaNuevo'
			,'EstadoCuentaEnc_Vista'
			,'Agregar a tabla EstadoCuentaVista_Enc'
			,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
			,CONVERT(VARCHAR(25),SYSTEM_USER)
			----------------------------------------------------------------
			*/
			INSERT INTO dbo.EstadoCuentaVista_Enc (
				IdLiquidacion
				,AnclaMes
				,FechaCorte
				,NumeroCuenta
				,Producto
				,GrupoAfinidad
				,nombreMercadeable
				,NombreTitular
				,Correo
				,cc_correo
				,NumeroTarjeta
				,Periodo
				,SaldoActualHNL
				,SaldoActualUSD
				,PagoMinimoHNL
				,PagoMinimoUSD
				,PagoAtrasadoHNL
				,PagoAtrasadoUSD
				,FechaMaximaPago
				,FechaMaximaPagoLetras
				,SaldoAntHNL
				,SaldoAntUSD
				,MonedaLimite
				,LimiteCompra
				,LimiteDisponible
				,MontoExtra
				,SaldoExtra
				,DisponibleExtra
				,InteresAdeudadosHNL
				,InteresAdeudadosUSD
				,InteresesDevengadosHNL
				,InteresesDevengadosUSD
				,InteresProyectadosHNL
				,InteresProyectadosUSD
				,TasaInteresHNL
				,TasaInteresUSD
				,DiasMoraHNL
				,DiasMoraUSD
				,CuotasVencidasHNL
				,CuotasVencidasUSD
				,DiasPagoDeuda
				,EstadoElectronico
				,productoDigient
				,puntosGanadosMes
				,puntosTotales
				,ahorroAcumuladoHNL
				,ahorroAcumuladoUSD
				,ahorroAnioActualHNL
				,ahorroAnioActualUSD
				,ahorroAnioPasadoHNL
				,ahorroAnioPasadoUSD
				,ahorroAcumuladoMesHNL
				,ahorroAcumuladoMesUSD
				,numeroDocumento
				,ruta
				,dir1
				,dir2
				,dir3
				,dir4
				,dir5
				,dir6
				,dir7
				,ciudad
				,tipoReporte
			) 
			SELECT 
				IdLiquidacion
				,AnclaMes
				,FechaCorte
				,NumeroCuenta
				,Producto
				,GrupoAfinidad
				,nombreMercadeable
				,NombreTitular
				,Correo
				,cc_correo
				,NumeroTarjeta
				,Periodo
				,SaldoActualHNL
				,SaldoActualUSD
				,PagoMinimoHNL
				,PagoMinimoUSD
				,PagoAtrasadoHNL
				,PagoAtrasadoUSD
				,FechaMaximaPago
				,FechaMaximaPagoLetras
				,SaldoAntHNL
				,SaldoAntUSD
				,MonedaLimite
				,LimiteCompra
				,LimiteDisponible
				,MontoExtra
				,SaldoExtra
				,DisponibleExtra
				,InteresAdeudadosHNL
				,InteresAdeudadosUSD
				,InteresesDevengadosHNL
				,InteresesDevengadosUSD
				,InteresProyectadosHNL
				,InteresProyectadosUSD
				,TasaInteresHNL
				,TasaInteresUSD
				,DiasMoraHNL
				,DiasMoraUSD
				,CuotasVencidasHNL
				,CuotasVencidasUSD
				,DiasPagoDeuda
				,EstadoElectronico
				,productoDigient
				,puntosGanadosMes
				,puntosTotales
				,ahorroAcumuladoHNL
				,ahorroAcumuladoUSD
				,ahorroAnioActualHNL
				,ahorroAnioActualUSD
				,ahorroAnioPasadoHNL
				,ahorroAnioPasadoUSD
				,ahorroAcumuladoMesHNL
				,ahorroAcumuladoMesUSD
				,numeroDocumento
				,ruta
				,dir1
				,dir2
				,dir3
				,dir4
				,dir5
				,dir6
				,dir7
				,ciudad
				,tipoReporte
			FROM dbo.EstadoCuentaPrevia_Enc
			WHERE FechaCorte = @Lv_FechaCorte
			and NumeroCuenta = @Pn_NumeroCuenta
			and tipoReporte = @Pv_tipoReporte
	
			----------------------------------------------------------------
			INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
			SELECT 
			GETDATE() 
			,'EstadoCuentaNuevo'
			,'EstadoCuentaEnc_Vista'
			,'Agregar a tabla EstadoCuentaVista_Det'
			,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
			,CONVERT(VARCHAR(25),SYSTEM_USER)
			----------------------------------------------------------------

			INSERT INTO dbo.EstadoCuentaVista_Det (
				AnclaMes
				,IdLiquidacion
				,NumeroCuenta
				,MovFecha
				,MovHora
				,CutRelacionado
				,MovGrupo
				,CodigoOperacion
				,MovDescripcion
				,Comprobante
				,MontoHNL
				,MontoUSD
				,idTipo
				,nombreAgrupamiento
				,orden
				,Cat
				,tipoReporte
			) 
			SELECT 
				AnclaMes
				,IdLiquidacion
				,NumeroCuenta
				,MovFecha
				,MovHora
				,CutRelacionado
				,MovGrupo
				,CodigoOperacion
				,MovDescripcion
				,Comprobante
				,MontoHNL
				,MontoUSD
				,idTipo
				,nombreAgrupamiento
				,orden
				,Cat
				,tipoReporte
			FROM dbo.EstadoCuentaPrevia_Det
			WHERE AnclaMes = CONVERT(NUMERIC,LEFT(CONVERT(NVARCHAR,@Lv_FechaCorte,112),6))
			and NumeroCuenta = @Pn_NumeroCuenta
			and tipoReporte = @Pv_tipoReporte
			----------------------------------------------------------------
			INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
			SELECT 
			GETDATE() 
			,'EstadoCuentaNuevo'
			,'EstadoCuentaEnc_Vista'
			,'Termino EstadoCuentaEnc_Vista'
			,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
			,CONVERT(VARCHAR(25),SYSTEM_USER)
			---------------------------------------------------------------- 
		COMMIT TRANSACTION EC
		SET @Pn_result  = 0
	END TRY
	BEGIN CATCH
		ROLLBACK TRANSACTION EC
		DECLARE @message as varchar(max)
		SELECT @message=ERROR_MESSAGE();
		----------------------------------------------------------------
		INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
		SELECT 
		GETDATE() 
		,'EstadoCuentaNuevo'
		,'EstadoCuentaEnc_Vista'
		,SUBSTRING(@message,1,100)
		,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
		,CONVERT(VARCHAR(25),SYSTEM_USER)
		----------------------------------------------------------------
		SET @Pn_result=1
	END CATCH
END;