USE [VASA]
GO

/****** Object:  StoredProcedure [dbo].[EstadoCuentaEnc_Vista]    Script Date: 10/12/2018 03:56:01 p.m. ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO
ALTER PROCEDURE [dbo].[EstadoCuentaEnc_Vista] 
  @Lv_FechaCorte DATEtime,
  @Pn_result INT OUTPUT
AS
/*************************************************************
 DESCRIPCION: Procedimiento para generar los estados de cuenta
 de tarjeta de creditos de cada corte.

 REVISIONES:
 Ver	Fecha		    Autor			    Descripcion
 ====	==========	============	==========================
 1.0	03/09/2018	mapastora	    Creacion del procedimiento   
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
			INSERT INTO dbo.EstadoCuentaVista_Enc_fFecha (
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

			INSERT INTO dbo.EstadoCuentaVista_Enc (
				AnclaMes
				,FechaCorte
				,IdLiquidacion
				,NumeroCuenta
				,Producto
				,GrupoAfinidad
				,nombreMercadeable
				,NombreTitular
				,Correo
				,cc_Correo
				,NumeroTarjeta
				,Periodo
				,SaldoActualUSD
				,PagoMinimoUSD
				,FechaMaximaPago
				,FechaMaximaPagoLetras
				,SaldoAntUSD
				,MonedaLimite
				,LimiteCompra
				,LimiteDisponible
				,MontoExtra
				,SaldoExtra
				,DisponibleExtra
				,cuotasAplicadas
				,TasaInteresUSD
				,SaldoIntra
				,DiasMoraUSD
				,CuotasVencidasUSD
				,EstadoElectronico
				,puntosTotales
				,ahorroAcumuladoUSD
				,ahorroAnioActualUSD
				,tipoReporte
				,SaldoActualUSD_CF
			) 
			SELECT 
				AnclaMes
				,FechaCorte
				,IdLiquidacion
				,NumeroCuenta
				,Producto
				,GrupoAfinidad
				,nombreMercadeable
				,NombreTitular
				,Correo
				,cc_Correo
				,NumeroTarjeta
				,Periodo
				,SaldoActualUSD
				,PagoMinimoUSD
				,FechaMaximaPago
				,FechaMaximaPagoLetras
				,SaldoAntUSD
				,MonedaLimite
				,LimiteCompra
				,LimiteDisponible
				,MontoExtra
				,SaldoExtra
				,DisponibleExtra
				,cuotasAplicadas
				,TasaInteresUSD
				,SaldoIntra
				,DiasMoraUSD
				,CuotasVencidasUSD
				,EstadoElectronico
				,puntosTotales
				,ahorroAcumuladoUSD
				,ahorroAnioActualUSD
				,tipoReporte
				,SaldoActualUSD_CF
			FROM dbo.EstadoCuentaPrevia_Enc
			WHERE FechaCorte = @Lv_FechaCorte
	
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
				,MovGrupo
				,CodigoOperacion
				,MovDescripcion
				,Comprobante
				,MontoUSD
				,idTipo
				,nombreAgrupamiento
				,nombreAgrupamientoMov
				,orden
				,ordenMov
				,tipoReporte
			) 
			SELECT 
				AnclaMes
				,IdLiquidacion
				,NumeroCuenta
				,MovFecha
				,MovHora
				,MovGrupo
				,CodigoOperacion
				,MovDescripcion
				,Comprobante
				,MontoUSD
				,idTipo
				,nombreAgrupamiento
				,nombreAgrupamientoMov
				,orden
				,ordenMov
				,tipoReporte
			FROM dbo.EstadoCuentaPrevia_Det
			WHERE AnclaMes = CONVERT(NUMERIC,LEFT(CONVERT(NVARCHAR,@Lv_FechaCorte,112),6))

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

GO
